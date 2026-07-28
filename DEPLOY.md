# Deployment Guide — Currículos IA

**Target stack:** Fly.io (main app + printer) + Supabase (PostgreSQL)
**Estimated time:** 15–25 minutes
**Last reviewed:** 2026-04-08

---

## ⚠️ Why NOT Vercel

This is **not** a Next.js app. It is a TanStack Start + Nitro full-stack server.
Vercel is not an option because:

1. No Vercel adapter is configured — Nitro outputs a Node.js server binary, not Vercel functions
2. PDF export requires a persistent **WebSocket connection to a Chromium browser service** (the printer) — Vercel has no support for this
3. Forcing Vercel would require rewriting the entire server layer

**Fly.io is the right choice** — it already has a complete `fly.toml` for both the main app and the printer service.

---

## 💰 Cost Reality Check

| Service                             | Free tier?                | Est. cost                 |
| ----------------------------------- | ------------------------- | ------------------------- |
| Supabase (PostgreSQL)               | Yes — 500MB, 2 projects   | $0                        |
| Fly.io — main app (1GB RAM)         | Partially — 3x 256MB free | ~$5.70/mo for 1GB         |
| Fly.io — printer (auto-scales to 0) | Included in allowance     | ~$0 (only runs on demand) |
| Domain curriculos.ia.br             | Already owned             | $0                        |

> **If you want $0:** Change the main app to 256MB RAM and set `FLAG_DISABLE_IMAGE_PROCESSING=true`.
> The printer uses 1GB but auto-stops to 0 (no cost when idle).
> Fly.io free tier includes 3 × shared-cpu-1x 256MB VMs — your two services likely fit.

---

## Prerequisites

You need these installed once. If already installed, skip.

```bash
# Install Fly CLI (macOS)
brew install flyctl

# Log in
fly auth login

# Verify you're logged in
fly auth whoami
```

You also need a [Supabase account](https://supabase.com) — you already have one.

---

## Step 1 — Create Supabase Database (5 minutes)

1. Go to **https://supabase.com/dashboard** → **New project**
2. Name it: `curriculosia`
3. Set a strong database password — **save it somewhere** (you'll need it twice)
4. Region: **South America (São Paulo)** — closest to your users
5. Click **Create new project** and wait ~2 minutes

Once created:

6. Go to **Project Settings → Database**
7. Find **Connection string → URI** section
8. Copy the **"Transaction pooler"** connection string (port 6543) — looks like:

   ```
   postgresql://postgres.XXXX:[YOUR-PASSWORD]@aws-0-sa-east-1.pooler.supabase.com:6543/postgres
   ```

   Add `?sslmode=verify-full` to the end:

   ```
   postgresql://postgres.XXXX:[YOUR-PASSWORD]@aws-0-sa-east-1.pooler.supabase.com:6543/postgres?sslmode=verify-full
   ```

   **Save this — it's your DATABASE_URL.**

9. Also copy the **"Session pooler"** or **Direct** connection (port 5432) for running migrations:
   ```
   postgresql://postgres:[YOUR-PASSWORD]@db.XXXX.supabase.co:5432/postgres?sslmode=verify-full
   ```
   **Save this separately — it's your MIGRATION_DATABASE_URL.**

---

## Step 2 — Generate a Secure Auth Secret

Run this command in your terminal:

```bash
openssl rand -hex 32
```

Copy the output. This is your `AUTH_SECRET`. Save it.

---

## Step 3 — Generate a Printer Token

Run:

```bash
openssl rand -hex 16
```

Copy the output. This is your `PRINTER_TOKEN`. Save it.

---

## Step 4 — Deploy the Printer Service

The printer is a separate Chromium/browserless container that the main app connects to for PDF generation.

```bash
cd /Users/marco/Products/repos/curriculosia/printer
```

### 4a. Create the Fly app (first time only)

```bash
fly apps create curriculosia-printer
```

If it says the app already exists, that's fine — continue.

### 4b. Set the printer token secret

Replace `YOUR_PRINTER_TOKEN` with the value from Step 3:

```bash
fly secrets set TOKEN=YOUR_PRINTER_TOKEN --app curriculosia-printer
```

### 4c. Deploy the printer

```bash
fly deploy --app curriculosia-printer
```

Wait for it to finish (about 2–3 minutes).

### 4d. Get the printer URL

```bash
fly status --app curriculosia-printer
```

The printer URL will be: `wss://curriculosia-printer.fly.dev`

Your full `PRINTER_ENDPOINT` value is:

```
wss://curriculosia-printer.fly.dev?token=YOUR_PRINTER_TOKEN
```

---

## Step 5 — Add Persistent Storage to the Main App

Without a persistent volume, any files uploaded by users (profile pictures, etc.) are lost every time Fly restarts the machine.

```bash
cd /Users/marco/Products/repos/curriculosia
```

### 5a. Create the volume (one-time)

```bash
fly volume create curriculosia_data --region iad --size 3 --app curriculosia
```

> **Judgment call:** If you want to change the region to `gru` (São Paulo, closer to Brazilian users), replace `iad` with `gru`. If you do this, also change `primary_region = 'iad'` to `primary_region = 'gru'` in `fly.toml`.

### 5b. Add mount to fly.toml

Open `fly.toml` and add these lines at the end of the file:

```toml
[[mounts]]
  source = "curriculosia_data"
  destination = "/data"
```

---

## Step 6 — Deploy the Main App

### 6a. Create the Fly app (first time only)

```bash
fly apps create curriculosia
```

If it already exists, continue.

### 6b. Set all secrets

Run these commands one by one. Replace each `YOUR_*` placeholder with the actual value.

Replace `YOUR_AUTH_SECRET` with the value from Step 2:

```bash
fly secrets set AUTH_SECRET=YOUR_AUTH_SECRET --app curriculosia
```

Replace `YOUR_DATABASE_URL` with the Transaction pooler URL from Step 1:

```bash
fly secrets set DATABASE_URL="YOUR_DATABASE_URL" --app curriculosia
```

Replace `YOUR_PRINTER_TOKEN` with the value from Step 3:

```bash
fly secrets set PRINTER_ENDPOINT="wss://curriculosia-printer.fly.dev?token=YOUR_PRINTER_TOKEN" --app curriculosia
```

Set the internal printer app URL (Fly.io private network — no change needed):

```bash
fly secrets set PRINTER_APP_URL="http://curriculosia.internal:3000" --app curriculosia
```

Set the public app URL (update after you connect the custom domain in Step 9):

```bash
fly secrets set APP_URL="https://curriculosia.fly.dev" --app curriculosia
```

Set timezone:

```bash
fly secrets set TZ="America/Sao_Paulo" --app curriculosia
```

### 6c. Optional: AI features

The app works without AI keys — AI resume suggestions will just be unavailable.
To enable AI, set at least one:

```bash
# Option A — OpenAI
fly secrets set OPENAI_API_KEY="sk-..." --app curriculosia

# Option B — Anthropic
fly secrets set ANTHROPIC_API_KEY="sk-ant-..." --app curriculosia
```

### 6d. Deploy

```bash
fly deploy --app curriculosia
```

This builds the Docker image and deploys it. Takes ~3–5 minutes.

---

## Step 7 — Run Database Migrations

After the first deploy, run the database migrations to create all tables.

```bash
fly ssh console --app curriculosia
```

Inside the SSH session:

```bash
cd /app
node -e "
const { migrate } = await import('./node_modules/drizzle-orm/node-postgres/migrator.js');
// runs via the app's own migration setup
" 2>/dev/null || pnpm db:migrate
```

> **If the above doesn't work**, run migrations locally against Supabase directly.
> Use the **direct connection** URL from Step 1 (port 5432):
>
> ```bash
> # In a new terminal on your local machine:
> cd /Users/marco/Products/repos/curriculosia
> DATABASE_URL="YOUR_MIGRATION_DATABASE_URL" pnpm db:push
> ```
>
> You need Node 24 and pnpm installed locally for this.

Exit the SSH session:

```bash
exit
```

---

## Step 8 — Sanity Check

### 8a. Check the healthcheck endpoint

```bash
curl https://curriculosia.fly.dev/api/health
```

You should see a JSON response like:

```json
{ "status": "ok", "database": "ok", "printer": "ok" }
```

If `"printer"` says `"error"`, wait 30 seconds and retry — the printer auto-starts on first request.

### 8b. Open the app

```bash
fly open --app curriculosia
```

Or visit **https://curriculosia.fly.dev** in your browser.

Create an account and try building a resume.

### 8c. Check logs if something is wrong

```bash
fly logs --app curriculosia
```

---

## Step 9 — Connect the Domain curriculos.ia.br

### 9a. Add the domain to Fly.io

```bash
fly certs add curriculos.ia.br --app curriculosia
fly certs add www.curriculos.ia.br --app curriculosia
```

After running each command, Fly will show you a **CNAME** or **A record** to set.
Copy those values.

### 9b. Update DNS at registro.br

1. Go to **https://registro.br** → log in → your domains → `ia.br` zone or `curriculos.ia.br`
2. Add/update these DNS records:

| Type  | Name             | Value                            | TTL  |
| ----- | ---------------- | -------------------------------- | ---- |
| CNAME | `curriculos`     | `[value from fly certs command]` | 3600 |
| CNAME | `www.curriculos` | `[value from fly certs command]` | 3600 |

> **Note:** `.ia.br` is a second-level domain. If you own `curriculos.ia.br` directly (not `ia.br`), you'll add the CNAME/A record in the registrar's DNS panel for `curriculos.ia.br`. The root domain `curriculos.ia.br` may need an A record instead of CNAME — Fly.io will tell you which.

### 9c. Wait for DNS propagation

DNS can take 5–60 minutes. Check with:

```bash
dig curriculos.ia.br
```

### 9d. Update APP_URL to the real domain

```bash
fly secrets set APP_URL="https://curriculos.ia.br" --app curriculosia
fly deploy --app curriculosia
```

---

## Step 10 — Optional: Enable Email

Without email, the app logs signup/verification emails to the console instead of sending them. This means:

- Users can sign up but won't receive a verification email
- Password reset won't work via email

To enable real email, set up a free [Resend](https://resend.com) account (free tier: 3000 emails/month):

1. Sign up at resend.com → get API key
2. Add your domain → verify DNS

```bash
fly secrets set SMTP_HOST="smtp.resend.com" --app curriculosia
fly secrets set SMTP_PORT="587" --app curriculosia
fly secrets set SMTP_USER="resend" --app curriculosia
fly secrets set SMTP_PASS="re_YOUR_API_KEY" --app curriculosia
fly secrets set SMTP_FROM="Currículos IA <noreply@curriculos.ia.br>" --app curriculosia
fly secrets set SMTP_SECURE="false" --app curriculosia
fly deploy --app curriculosia
```

---

## Rollback

If something breaks after a deploy:

```bash
# See recent releases
fly releases --app curriculosia

# Roll back to the previous version
fly deploy --image [IMAGE_FROM_PREVIOUS_RELEASE] --app curriculosia
```

Or to fully restart the current version:

```bash
fly machine restart --app curriculosia
```

---

## Summary of All Env Vars

| Variable                                | Required | Where to get it                                           |
| --------------------------------------- | -------- | --------------------------------------------------------- |
| `TZ`                                    | Yes      | Set to `America/Sao_Paulo`                                |
| `APP_URL`                               | Yes      | Your domain or `https://curriculosia.fly.dev`             |
| `DATABASE_URL`                          | Yes      | Supabase Transaction pooler URL (Step 1)                  |
| `AUTH_SECRET`                           | Yes      | `openssl rand -hex 32` (Step 2)                           |
| `PRINTER_ENDPOINT`                      | Yes      | `wss://curriculosia-printer.fly.dev?token=TOKEN` (Step 4) |
| `PRINTER_APP_URL`                       | Yes      | `http://curriculosia.internal:3000`                       |
| `OPENAI_API_KEY` or `ANTHROPIC_API_KEY` | No       | Only needed for AI features                               |
| `SMTP_*`                                | No       | Emails log to console without this                        |
| `S3_*`                                  | No       | Files stored at `/data` on the volume without this        |
| `GOOGLE_CLIENT_ID/SECRET`               | No       | Google OAuth (social login)                               |
| `GITHUB_CLIENT_ID/SECRET`               | No       | GitHub OAuth (social login)                               |

---

## What Claude Code Can Do Automatically vs. What You Must Do

### Claude Code can do this automatically — just ask:

- Add `[[mounts]]` block to `fly.toml` (Step 5b — already done if following this guide)
- Change the main app region from `iad` to `gru` in `fly.toml`
- Lower the main app to 512MB or 256MB RAM in `fly.toml` to fit the free tier
- Add `FLAG_DISABLE_IMAGE_PROCESSING=true` to reduce memory usage

### You must do these manually:

- Create the Supabase project and copy the database URL
- Generate AUTH_SECRET and PRINTER_TOKEN (two `openssl` commands)
- Run `fly secrets set` commands (secrets go directly to Fly — never into files)
- Configure DNS at registro.br
- Sign up for Resend if you want email (optional)
