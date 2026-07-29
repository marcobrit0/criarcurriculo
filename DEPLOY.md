# Deployment Guide — Currículos IA

**Target stack:** Fly.io (main app + printer) + Supabase (PostgreSQL)
**Estimated time:** 15–25 minutes
**Last reviewed:** 2026-07-28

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

| Service                             | Free tier?                         | Cost model                         |
| ----------------------------------- | ---------------------------------- | ---------------------------------- |
| Supabase (PostgreSQL)               | Free plan available                | Check current project limits       |
| Fly.io — main app (1GB RAM)         | No free tier for new organisations | Pay as you go                      |
| Fly.io — printer (auto-scales to 0) | No free tier for new organisations | Pay as you go; auto-stop saves CPU |
| Domain curriculos.ia.br             | Already owned                      | Existing domain cost               |

New Fly.io organisations require a payment card and use pay-as-you-go pricing.
Legacy free allowances apply only to eligible organisations that retained a
discontinued plan. Reducing RAM and enabling auto-stop lowers usage, but does
not guarantee a $0 bill because stopped Machines retain billable root
filesystems and volumes remain billable. Check the current
[Fly.io pricing documentation](https://fly.io/docs/about/pricing/) and calculator
before deploying.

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
  destination = "/app/data"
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

For an initial deployment without SMTP, explicitly opt in to console-logged
emails. Production otherwise refuses to start when the SMTP configuration is
incomplete:

```bash
fly secrets set EMAIL_TRANSPORT="console" --app curriculosia
```

### 6c. Optional: AI features

The default `FLAG_AI_MODE="byo"` requires each user to supply their own provider
credentials. No server AI key is needed in that mode.

To provide managed AI through OpenRouter, set the server key and choose
`managed` (Premium users only) or `both` (managed for Premium users, BYO for
free users):

```bash
fly secrets set OPENROUTER_API_KEY="sk-or-..." FLAG_AI_MODE="managed" --app curriculosia
```

### 6d. Optional: Stripe billing

Billing is disabled by default. Enabling it is a separate live commercial
operation: create and review the Stripe products, prices, webhook and Customer
Portal before setting these secrets:

```bash
fly secrets set \
  BILLING_ENABLED="true" \
  STRIPE_SECRET_KEY="sk_live_..." \
  STRIPE_WEBHOOK_SECRET="whsec_..." \
  STRIPE_PRICE_ID_PREMIUM_MONTHLY="price_..." \
  STRIPE_PRICE_ID_PREMIUM_ANNUAL="price_..." \
  STRIPE_PRICE_ID_EXPORT_UNLOCK="price_..." \
  --app curriculosia
```

When `BILLING_ENABLED=true`, all five `STRIPE_*` values above are required and
production refuses to start if any is missing. Configure the Stripe webhook as
`https://<app-host>/api/webhooks/stripe` for:

- `checkout.session.completed`
- `customer.subscription.created`, `.updated` and `.deleted`
- `invoice.payment_succeeded` and `invoice.payment_failed`

Enable and configure the Stripe Customer Portal under **Settings → Billing →
Customer Portal**. Do not enable live billing without separate manual approval
of the catalogue, prices, webhook and return flow.

### 6e. Deploy

```bash
fly deploy --app curriculosia
```

This builds the Docker image and deploys it. Takes ~3–5 minutes.

---

## Step 7 — Verify Database Migrations

The app runs Drizzle migrations during startup and fails the deployment if a
migration fails. After the first deploy, inspect the logs:

```bash
fly logs --app curriculosia
```

Confirm the logs contain `Database migrations completed`, then verify the
Drizzle migrations table exists in the Supabase database. Do not run a separate
schema push against production.

---

## Step 8 — Sanity Check

### 8a. Check the healthcheck endpoint

```bash
curl https://curriculosia.fly.dev/api/health
```

The endpoint returns HTTP 200 only when every dependency is healthy. Its
response has nested check objects:

```json
{
  "service": "curriculosia",
  "status": "healthy",
  "database": { "status": "healthy", "latencyMs": 12 },
  "printer": { "status": "healthy", "latencyMs": 34 },
  "storage": { "status": "healthy", "latencyMs": 8 }
}
```

If the endpoint returns HTTP 503 or `printer.status` is `"unhealthy"`, wait 30
seconds and retry — the printer auto-starts on first request.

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

## Deployment Env Vars Covered by This Guide

| Variable                          | Required | Where to get it                                               |
| --------------------------------- | -------- | ------------------------------------------------------------- |
| `TZ`                              | Yes      | Set to `America/Sao_Paulo`                                    |
| `APP_URL`                         | Yes      | Your domain or `https://curriculosia.fly.dev`                 |
| `DATABASE_URL`                    | Yes      | Supabase Transaction pooler URL (Step 1)                      |
| `AUTH_SECRET`                     | Yes      | `openssl rand -hex 32` (Step 2)                               |
| `PRINTER_ENDPOINT`                | Yes      | `wss://curriculosia-printer.fly.dev?token=TOKEN` (Step 4)     |
| `PRINTER_APP_URL`                 | Yes      | `http://curriculosia.internal:3000`                           |
| `EMAIL_TRANSPORT`                 | Yes\*    | Set to `console` when SMTP is intentionally deferred          |
| `SMTP_HOST/USER/PASS/FROM`        | Yes\*    | Required instead of console transport for real email delivery |
| `FLAG_AI_MODE`                    | No       | `byo` (default), `managed`, or `both`                         |
| `OPENROUTER_API_KEY`              | No       | Required when `FLAG_AI_MODE` is `managed` or `both`           |
| `BILLING_ENABLED`                 | No       | `false` by default; requires all five Stripe values when true |
| `STRIPE_SECRET_KEY`               | No\*     | Stripe secret key                                             |
| `STRIPE_WEBHOOK_SECRET`           | No\*     | Stripe webhook signing secret                                 |
| `STRIPE_PRICE_ID_PREMIUM_MONTHLY` | No\*     | Monthly Premium Price ID                                      |
| `STRIPE_PRICE_ID_PREMIUM_ANNUAL`  | No\*     | Annual Premium Price ID                                       |
| `STRIPE_PRICE_ID_EXPORT_UNLOCK`   | No\*     | One-time Export Pass Price ID                                 |
| `STRIPE_PORTAL_RETURN_URL`        | No       | Optional Customer Portal return URL                           |
| `S3_*`                            | No       | Files stored at `/app/data` on the volume without this        |
| `GOOGLE_CLIENT_ID/SECRET`         | No       | Google OAuth (social login)                                   |
| `GITHUB_CLIENT_ID/SECRET`         | No       | GitHub OAuth (social login)                                   |

`*` Production requires either complete SMTP settings or
`EMAIL_TRANSPORT="console"`. All five Stripe values marked `No*` become required
together when `BILLING_ENABLED=true`.

---

## What Claude Code Can Do Automatically vs. What You Must Do

### Claude Code can do this automatically — just ask:

- Add `[[mounts]]` block to `fly.toml` (Step 5b — already done if following this guide)
- Change the main app region from `iad` to `gru` in `fly.toml`
- Lower the main app to 512MB or 256MB RAM in `fly.toml` to reduce usage cost
- Add `FLAG_DISABLE_IMAGE_PROCESSING=true` to reduce memory usage

### You must do these manually:

- Create the Supabase project and copy the database URL
- Generate AUTH_SECRET and PRINTER_TOKEN (two `openssl` commands)
- Run `fly secrets set` commands (secrets go directly to Fly — never into files)
- Configure DNS at registro.br
- Sign up for Resend if you want email (optional)
