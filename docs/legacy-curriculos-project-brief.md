# Archived Currículos IA Project Brief

> Historical planning document only. This brief describes an earlier Next.js,
> local-storage MVP and is not authoritative for the current application. Read
> [`AGENTS.md`](../AGENTS.md) for the current TanStack Start architecture,
> persistence model, repository structure, and development commands.

Currículos IA — Project Brief

🎯 Product Description

Currículos IA is a Brazilian Portuguese CV and cover letter builder.
The focus is on speed, simplicity, and ATS-friendly text for the Brazilian job market.
• AI-generated content: professional summary, experience bullets (impact-first), skills, cover letter.
• Wizard-style input: friendly step-by-step form, similar to Typeform flow.
• Templates: for v1, two free templates only — Simples (single column) and Profissional (two columns).
• Exports: user can download their CV as PDF or DOCX.
• No accounts in v1: all data is local, stored in localStorage.
• Privacy-first: no server persistence, AI/API calls are stateless.

🎯 Goals (v1)
• Deliver a working MVP where a user can land, fill out the wizard, and download a CV.
• Make it fast and reliable (no laggy wizard, minimal AI latency).
• Be SEO-ready with static marketing pages.
• Keep the architecture clean so v2 (accounts, paid templates) can layer on smoothly.

🔮 Goals (v2+)
• Add account creation & saved drafts.
• Paid template marketplace (Stripe Checkout).
• Richer template variety, premium exports (design-heavy, multi-page).
• JD matcher improvements (keyword extraction & optimization).

⸻

🏗 Structure

Marketing Pages (app/(marketing)/)
• / (homepage with CTA to wizard)
• /modelo-de-curriculo, /curriculo-simples, etc. (SEO landing pages)
• /curriculo-por-area/[slug] (dynamic routes per career area)

Wizard (app/(app)/wizard/)
• Multi-step flow: 1. Dados pessoais 2. Experiência 3. Formação 4. Idiomas & Habilidades 5. Resumo profissional 6. Concluir → Review/Download screen

Download Screen (app/(app)/download/)
• Loads resume data from localStorage.
• Template selector (Simples vs Profissional).
• Preview (HTML → print styles).
• Buttons to download PDF / DOCX (via API routes).

API Routes (app/api/)
• /export/pdf → generate PDF (Playwright or similar).
• /export/docx → generate DOCX (docx lib).
• (Stateless; no DB writes.)

Components
• components/wizard/ → WizardController, StepView, NavButtons, SlideTransition
• components/fields/ → TextField, TextAreaField, SelectField, RepeaterField, etc.
• components/builder/ → TemplateSimple, TemplatePro
• components/common/ → Container, Section

Config & Libs
• lib/config/wizard/steps.ts → defines steps + fields.
• lib/forms/schemas.ts → Zod schemas per step.
• lib/forms/registry.ts → maps question type → field component.
• lib/forms/autosave.ts → localStorage helpers.

⸻

✅ Do’s
• Keep components dumb: UI should be config-driven.
• Validate early: use Zod schemas per step.
• Persist locally: autosave everything in localStorage.
• SSR/SSG for SEO: marketing pages should be pre-rendered.
• Tailwind utility-first: no custom CSS unless for print styles.
• Framer Motion: only in SlideTransition for step changes.
• Keep flows short: each step should take ≤ 1 min.

❌ Don’ts
• Don’t introduce user accounts, sessions, or DB in v1.
• Don’t add more than 2 templates in v1.
• Don’t over-engineer forms — start with text inputs; add repeater fields later.
• Don’t persist resumes server-side.
• Don’t gate downloads (all free in v1).
• Don’t let Codex mix marketing and wizard logic in the same file.

⸻

🛠 Tech Notes
• Next.js 14 (App Router), TypeScript, Tailwind.
• UI components: shadcn/ui.
• Forms: React Hook Form + Zod.
• Animations: Framer Motion (SlideTransition only).
• Exports: Playwright for PDF, docx lib for DOCX.
• Storage: localStorage only in v1.
• Payments: not in v1, Stripe reserved for v2.
