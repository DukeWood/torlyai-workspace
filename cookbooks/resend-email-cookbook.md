# Resend Email Cookbook

**Version:** 1.0.0
**Last Updated:** March 7, 2026

How TorlyAI uses Resend to send transactional and value-selling emails from the torly.ai website. Covers SDK setup, domain verification, the Autopilot contact form flow, confirmation email design, and environment configuration across local dev and Vercel production.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Resend Account & Domain](#2-resend-account--domain)
3. [SDK Integration](#3-sdk-integration)
4. [Email Flows](#4-email-flows)
5. [Confirmation Email Template](#5-confirmation-email-template)
6. [Environment Configuration](#6-environment-configuration)
7. [Testing](#7-testing)
8. [Monitoring & Logs](#8-monitoring--logs)
9. [Troubleshooting](#9-troubleshooting)
10. [Appendix A: Email Marketing for AI-Native Startups](#appendix-a-email-marketing-for-ai-native-startups)

---

## 1. Architecture Overview

### 1.1 Email Flow Diagram

```
User fills contact form
        │
        ▼
AutopilotContactModal.tsx
  POST /api/contact/autopilot
        │
        ▼
┌─────────────────────────┐
│  route.ts (API Route)   │
│                         │
│  resend.emails.send()   │──► Promise.all
│  × 2 parallel calls     │
└────────┬────────────────┘
         │
    ┌────┴────┐
    ▼         ▼
Internal   Confirmation
  email      email
    │         │
    ▼         ▼
Autopilot@   Enquirer's
innovatorly  inbox
.ai          (value-sell)
```

### 1.2 Two-Email Pattern

Every contact form submission triggers two emails in parallel:

| Email | Recipient | Format | Purpose |
|-------|-----------|--------|---------|
| **Internal notification** | `Autopilot@innovatorly.ai` | Plain text | Alert the sales team, includes `replyTo` for quick response |
| **Confirmation + value-sell** | The enquirer | Branded HTML | Thank them, reinforce Autopilot value props, CTA to download |

Both emails fire via `Promise.all` — if one fails, the other still succeeds. The form always returns success to the user regardless of email delivery status (graceful degradation).

### 1.3 Key Files

| File | Repo | Purpose |
|------|------|---------|
| `app/api/contact/autopilot/route.ts` | torlyAI (website) | API route — sends both emails |
| `components/pricing/AutopilotContactModal.tsx` | torlyAI (website) | Contact form UI |
| `.env.local` | torlyAI (website) | Local dev env vars |

---

## 2. Resend Account & Domain

### 2.1 Account

Resend is used via API key (no team/org setup needed). The API key is stored in:

| Location | Key Name | Purpose |
|----------|----------|---------|
| macOS Keychain | `torlyai-resend-api-key` (account: `torlyai`) | Source of truth |
| `.env.local` | `RESEND_API_KEY` | Local development |
| Vercel (production) | `RESEND_API_KEY` | Production deployment |

### 2.2 Domain Verification

The `torly.ai` domain is verified in Resend, allowing emails from any `@torly.ai` address.

**Current sender:** `TorlyAI <noreply@torly.ai>`

**DNS records required for verification:**

| Type | Name | Value | Purpose |
|------|------|-------|---------|
| MX | `send._domainkey` | Resend's MX value | DKIM signing |
| TXT | `send._domainkey` | Resend's DKIM key | Email authentication |
| TXT | `@` | `v=spf1 include:resend.com ~all` | SPF authorization |

To check verification status: [Resend Dashboard → Domains](https://resend.com/domains)

### 2.3 Sender Addresses

| Address | Usage |
|---------|-------|
| `noreply@torly.ai` | Transactional emails (confirmations, receipts) |
| `onboarding@resend.dev` | Fallback for testing (Resend's sandbox domain) |

**Receiving address:** `Autopilot@innovatorly.ai` — this is a Google Workspace mailbox, not a Resend address. Resend only handles *sending*.

---

## 3. SDK Integration

### 3.1 Installation

```bash
cd torlyAI && bun add resend
```

Current version: `resend@6.9.3`

### 3.2 SDK Patterns (Guardrails)

The Resend SDK has specific conventions that differ from the REST API:

| Pattern | Correct (SDK) | Wrong (REST API style) |
|---------|---------------|----------------------|
| Import | `import { Resend } from 'resend'` | `import Resend from 'resend'` |
| Init | `new Resend(process.env.RESEND_API_KEY)` | `new Resend({ apiKey: '...' })` |
| Error handling | `const { data, error } = await resend.emails.send(...)` | `try { await resend.emails.send(...) } catch (e) {}` |
| Reply-to | `replyTo: 'user@example.com'` | `reply_to: 'user@example.com'` |
| Recipients | `to: ['user@example.com']` | `to: 'user@example.com'` |

### 3.3 Client Initialization

```typescript
import { Resend } from 'resend'

// Module-level — created once, reused across requests
const resend = process.env.RESEND_API_KEY
  ? new Resend(process.env.RESEND_API_KEY)
  : null
```

**Why module-level?** In Next.js API routes on Vercel, the module is loaded once per cold start and reused across warm invocations. Creating the client at module scope avoids re-instantiation on every request. The client is stateless (no connection pool), so this is safe.

**Why conditional?** If `RESEND_API_KEY` is not set (e.g., a contributor running locally without credentials), the route still works — it just skips email sending and logs the enquiry.

### 3.4 The `{ data, error }` Pattern

```typescript
const { data, error } = await resend.emails.send({
  from: 'TorlyAI <noreply@torly.ai>',
  to: ['recipient@example.com'],
  subject: 'Hello',
  text: 'World',
})

if (error) {
  // error is a typed object: { statusCode, message, name }
  console.error('Resend error:', error)
} else {
  // data contains: { id: 'email-id-string' }
  console.log('Sent:', data.id)
}
```

This is a Go-style error-as-value pattern. The SDK **does not throw** on API errors (4xx, 5xx). Wrapping SDK calls in try/catch would only catch network failures, not Resend API errors.

---

## 4. Email Flows

### 4.1 Autopilot Contact Form

**Trigger:** User submits the "Talk to Our Autopilot Team" modal on the pricing page.

**Validation:**
1. `name` and `email` are required (400 if missing)
2. Email format check via regex (400 if invalid)

**On submit (if Resend configured):**
```
Promise.all([
  notification → Autopilot@innovatorly.ai,
  confirmation → enquirer's email
])
```

**On submit (if Resend not configured):**
- Logs the enquiry to Vercel logs for manual follow-up

**Always:**
- Logs `[Contact] Autopilot enquiry | name=... | email=... | message=...` for audit trail

### 4.2 Internal Notification Email

| Field | Value |
|-------|-------|
| From | `noreply@torly.ai` |
| To | `Autopilot@innovatorly.ai` |
| Reply-To | Enquirer's email |
| Subject | `Autopilot Enquiry from {name}` |
| Format | Plain text |

The `replyTo` field means the sales team can hit "Reply" in their email client and it goes directly to the enquirer — no copy-pasting addresses.

### 4.3 Confirmation Email (Value-Sell)

| Field | Value |
|-------|-------|
| From | `noreply@torly.ai` |
| To | Enquirer's email |
| Reply-To | `Autopilot@innovatorly.ai` |
| Subject | `Thanks for your interest in TorlyAI Autopilot, {firstName}!` |
| Format | Branded HTML |

The `replyTo` points back to the sales team, so if the enquirer replies to the confirmation, it lands in the Autopilot inbox.

---

## 5. Confirmation Email Template

### 5.1 Design Principles

- **Inline styles only** — email clients strip `<style>` blocks (Outlook, Gmail, Yahoo)
- **Table-based layout** — `flexbox` and `grid` have inconsistent email client support
- **System font stack** — `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`
- **Max-width 600px** — standard email content width
- **No JavaScript** — email clients strip all scripts

### 5.2 Structure

```
┌─ Amber gradient bar (4px) ──────────────┐
│                                          │
│  [TorlyAI Logo]                          │
│                                          │
│  Thanks for reaching out, {firstName}!   │
│  We'll get back within 24 hours.         │
│                                          │
│  ─────────────────────────────────       │
│                                          │
│  Why founders choose Autopilot           │
│                                          │
│  ⚡ 6 AI agents work on your app         │
│  📊 Complete submission-ready package     │
│  🔒 Your data stays private              │
│  🚀 Weeks of work in days                │
│                                          │
│  [ Download TorlyAI Free ]  ← CTA       │
│  Start free, upgrade when ready          │
│                                          │
└──────────────────────────────────────────┘

  TorlyAI by Innovatorly.ai
  London, United Kingdom
```

### 5.3 Value Propositions (4 Blocks)

| Icon | Headline | Key Message |
|------|----------|-------------|
| ⚡ | 6 AI agents work on your application | Strategy, writing, financial modelling, compliance, QA — trained on IFV requirements |
| 📊 | Complete submission-ready package | BP, financial model, pitch deck, evidence pack, interview prep — aligned to endorsement criteria |
| 🔒 | Your data stays private | Local-first, AES-256 encryption, no cloud storage, GDPR compliant |
| 🚀 | Weeks of work in days | Most founders finish in under a week; Autopilot includes priority support |

### 5.4 CTA Strategy

The CTA button says **"Download TorlyAI Free"** (not "Buy Autopilot") because:
1. Lower friction — free download is a smaller ask than a purchase
2. Product-led growth — let them experience the tool first
3. The subtitle "Start with the free tier — upgrade to Autopilot when you're ready" plants the upgrade seed

### 5.5 Logo Reference

The logo is served from the website's public directory:

```
URL:  https://torly.ai/torlyai-logo.png
File: torlyAI/public/torlyai-logo.png
```

---

## 6. Environment Configuration

### 6.1 Required Environment Variables

| Variable | Required | Default | Example |
|----------|----------|---------|---------|
| `RESEND_API_KEY` | Yes (for email) | — | `re_KzD4...` |
| `RESEND_FROM_EMAIL` | No | `TorlyAI <onboarding@resend.dev>` | `TorlyAI <noreply@torly.ai>` |

### 6.2 Local Development

```bash
# torlyAI/.env.local
RESEND_API_KEY=re_KzD4AGAJ_7bUiZT4WcnBDVn5t2AwQtc76
RESEND_FROM_EMAIL=TorlyAI <noreply@torly.ai>
```

### 6.3 Vercel Production

Added via CLI:

```bash
cd torlyAI
vercel env add RESEND_API_KEY production
vercel env add RESEND_FROM_EMAIL production
```

Verify with:

```bash
vercel env ls
```

**Important:** After adding env vars, the next deployment picks them up automatically. No manual redeploy needed if a git push is already triggering a build.

### 6.4 Keychain Reference

```bash
# Retrieve API key
security find-generic-password -s "torlyai-resend-api-key" -a "torlyai" -w

# Store API key
security add-generic-password -s "torlyai-resend-api-key" -a "torlyai" -w "re_..."
```

---

## 7. Testing

### 7.1 Quick CLI Test

Send a test email directly with Node.js:

```bash
cd torlyAI && node -e "
const { Resend } = require('resend');
const resend = new Resend(process.env.RESEND_API_KEY);

(async () => {
  const { data, error } = await resend.emails.send({
    from: 'TorlyAI <noreply@torly.ai>',
    to: ['jason@innovatorly.ai'],
    subject: 'Test Email — ' + new Date().toISOString(),
    text: 'Resend SDK integration test.',
  });
  console.log(error ? 'ERROR: ' + JSON.stringify(error) : 'OK: ' + data.id);
})();
"
```

### 7.2 Test the Full Contact Flow

```bash
curl -X POST http://localhost:3000/api/contact/autopilot \
  -H "Content-Type: application/json" \
  -d '{"name":"Test User","email":"jason@innovatorly.ai","message":"Testing contact form"}'
```

Expected response: `{"success":true}`

Expected emails:
1. Internal notification → `Autopilot@innovatorly.ai`
2. Confirmation → `jason@innovatorly.ai`

### 7.3 Sandbox vs Production

| Domain | Behaviour |
|--------|-----------|
| `onboarding@resend.dev` | Resend sandbox — emails delivered but marked as test |
| `noreply@torly.ai` | Production — requires verified `torly.ai` domain |

If `torly.ai` verification lapses, emails from `@torly.ai` will fail. The fallback `onboarding@resend.dev` ensures the route doesn't break entirely.

---

## 8. Monitoring & Logs

### 8.1 Vercel Logs

All email events are logged with the `[Contact]` prefix:

```
[Contact] Notification sent: 711e3109-6586-488c-9e27-7909fe63fd94
[Contact] Confirmation sent: a952f8b2-f03d-43b9-a874-3329d05aabb6
[Contact] Autopilot enquiry | name=Jason | email=jason@innovatorly.ai | message=...
```

Filter in Vercel dashboard: **Runtime Logs → search `[Contact]`**

### 8.2 Resend Dashboard

- **Emails tab:** See all sent emails with delivery status (delivered, bounced, complained)
- **Logs tab:** Detailed event timeline per email
- **Analytics:** Open rates, click rates, bounce rates

Dashboard URL: [resend.com/emails](https://resend.com/emails)

### 8.3 Error Patterns

| Error | Cause | Fix |
|-------|-------|-----|
| `missing_api_key` | `RESEND_API_KEY` not set | Add to `.env.local` or Vercel |
| `validation_error` | Invalid `from` address or unverified domain | Check domain verification |
| `rate_limit_exceeded` | >2 emails/second on free plan | Upgrade Resend plan or add delay |
| `not_found` (domain) | `torly.ai` domain deleted or unverified | Re-verify in Resend dashboard |

---

## 9. Troubleshooting

### Emails not arriving

1. **Check Vercel logs** for `[Contact]` entries — is the route being called?
2. **Check Resend dashboard** — is the email showing as "delivered" or "bounced"?
3. **Check spam folder** — new sender domains often land in spam initially
4. **Verify domain** — run `dig TXT torly.ai` and check for SPF/DKIM records

### Confirmation email looks broken

- **Missing logo:** Verify `https://torly.ai/torlyai-logo.png` loads in a browser
- **Broken layout in Outlook:** Outlook uses Word's rendering engine — avoid `border-radius`, `box-shadow` on critical elements. The current template degrades gracefully.
- **Dark mode issues:** Some email clients invert colours. The template uses explicit background colours to minimise dark mode problems.

### `resend` is null in production

The `resend` client is initialised at module scope. If `RESEND_API_KEY` isn't set at deploy time, `resend` will be `null` for the lifetime of that deployment. **After adding the env var, trigger a new deployment** (push to git or run `vercel --prod`).

---

## Appendix A: Email Marketing for AI-Native Startups

Best practices for transactional and growth email at early-stage AI startups like TorlyAI, synthesised from patterns used by Resend, Vercel, Linear, Notion, and other developer-tool companies.

### A.1 The Three Email Tiers

| Tier | Purpose | Examples | Send Volume |
|------|---------|----------|-------------|
| **Transactional** | System events the user expects | Signup confirmation, password reset, receipt | Immediate, 1:1 |
| **Triggered** | Behaviour-based value delivery | Onboarding sequence, feature adoption, re-engagement | Event-driven |
| **Broadcast** | Company updates to opted-in list | Product launch, changelog, case studies | Weekly/monthly |

**Rule of thumb:** Start with Tier 1 (transactional). Add Tier 2 (triggered) when you have product-market fit. Only add Tier 3 (broadcast) when you have >500 engaged users.

TorlyAI is currently at **Tier 1 + early Tier 2** (the confirmation value-sell is a triggered email disguised as a transactional receipt).

### A.2 The Confirmation Email as a Growth Lever

Most startups treat confirmation emails as throwaway receipts. For AI-native startups, the confirmation email is your highest-converting marketing surface because:

1. **100% open rate** — the user just submitted a form and is actively looking for your response
2. **Peak intent** — they're researching your product *right now*
3. **Trust established** — they gave you their email, which means they trust you enough to listen
4. **No unsubscribe needed** — transactional emails don't require CAN-SPAM unsubscribe links

**The TorlyAI pattern:**
```
Thank you → Value reinforcement → Low-friction CTA
         (not "Buy now" but "Download free")
```

### A.3 Email Design for AI Products

#### Tone: Competent, Not Corporate

AI startup emails should sound like a knowledgeable colleague, not a marketing department:

| Instead of | Write |
|-----------|-------|
| "We're thrilled to announce..." | "Here's what's new:" |
| "Our cutting-edge AI solution..." | "6 AI agents handle your application" |
| "Don't miss this limited-time offer!" | "Start free — upgrade when you're ready" |
| "Dear Valued Customer" | Use their first name |

#### Visual: Clean, Product-Forward

- **One CTA per email** — multiple buttons dilute conversion
- **Show the product** — a screenshot or GIF of your AI in action outperforms stock imagery
- **Minimal branding** — logo + accent colour is enough. Heavy branding signals "marketing email" and triggers the spam reflex
- **Mobile-first** — 60%+ of emails are opened on mobile. Test at 375px width

#### Technical: Deliverability Matters More Than Design

- **Authenticate everything** — SPF, DKIM, DMARC. Without these, Gmail and Outlook will flag you
- **Keep HTML under 100KB** — large emails get clipped in Gmail ("View entire message")
- **Text-to-image ratio** — at least 60% text, 40% images. Image-heavy emails trigger spam filters
- **Alt text on all images** — many email clients block images by default

### A.4 The AI Startup Onboarding Sequence

A 5-email triggered sequence for new signups, designed for products with a free-to-paid conversion model:

| # | Timing | Subject Line Pattern | Content |
|---|--------|---------------------|---------|
| 1 | Immediate | "Welcome, {name} — here's your quick start" | Setup guide, first action CTA |
| 2 | Day 2 | "Did you try {key feature}?" | Feature spotlight with use case |
| 3 | Day 5 | "{name}, here's what {similar user} built" | Social proof / case study |
| 4 | Day 10 | "Your free plan includes..." | Gentle upsell showing limits approaching |
| 5 | Day 21 | "Need help with your {project}?" | Personal outreach from founder |

**Key principles:**
- Email 1 is about **activation** (get them to do one thing)
- Emails 2-3 are about **value delivery** (show, don't tell)
- Email 4 is about **natural upsell** (usage-based, not time-based)
- Email 5 is about **human connection** (founder email breaks the automation pattern)

### A.5 Metrics That Matter

| Metric | Good | Great | Red Flag |
|--------|------|-------|----------|
| **Open rate** (transactional) | 70%+ | 85%+ | <50% |
| **Open rate** (triggered) | 40%+ | 55%+ | <25% |
| **Click rate** (CTA) | 5%+ | 10%+ | <2% |
| **Bounce rate** | <2% | <0.5% | >5% |
| **Spam complaint** | <0.1% | <0.03% | >0.3% |
| **Unsubscribe** (broadcast) | <0.5% | <0.2% | >1% |

**AI-native benchmark:** Your confirmation/onboarding emails should outperform industry averages because your audience is self-selected (they came to you for a specific problem).

### A.6 Resend-Specific Tips

| Feature | How to Use It |
|---------|---------------|
| **Audiences** | Segment users by plan tier (Free, Premium, Autopilot) for targeted broadcasts |
| **Batch API** | `resend.batch.send([...])` for sending multiple different emails in one API call |
| **Scheduled sends** | `scheduledAt: 'in 1 hour'` — useful for onboarding drip sequences |
| **React Email** | Build templates as React components with `@react-email/components` — type-safe, testable, preview locally |
| **Webhooks** | Listen for `email.delivered`, `email.bounced`, `email.complained` to track deliverability |
| **Tags** | Add `tags: [{ name: 'flow', value: 'autopilot-contact' }]` for filtering in dashboard |

### A.7 Future Email Roadmap for TorlyAI

| Priority | Email | Trigger | Status |
|----------|-------|---------|--------|
| **Done** | Autopilot enquiry confirmation | Contact form submit | Live |
| **Next** | Welcome email | Supabase auth signup | Planned |
| **Next** | Desktop download follow-up | Download link clicked | Planned |
| **Later** | Onboarding sequence (5 emails) | First app launch | Planned |
| **Later** | Weekly progress digest | Has active project | Planned |
| **Later** | Subscription receipt | Stripe payment success | Planned |

### A.8 Legal Compliance

| Regulation | Requirement | TorlyAI Status |
|------------|-------------|----------------|
| **UK GDPR** | Consent for marketing emails; legitimate interest OK for transactional | Transactional only (no marketing consent needed yet) |
| **CAN-SPAM** | Unsubscribe link in commercial emails | Not required for transactional |
| **PECR** | Cookie consent separate from email consent | Handled by website cookie banner |

**When adding broadcast emails (Tier 3):** Add an unsubscribe link, honour opt-outs within 10 days, and record consent timestamps in Supabase.
