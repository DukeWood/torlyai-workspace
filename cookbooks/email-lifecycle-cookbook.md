# Email Lifecycle & Sequential Tracking Cookbook

**Version:** 1.0.0
**Last Updated:** March 12, 2026

How TorlyAI manages the complete email lifecycle — from user signup to payment recovery. Covers all 7 transactional email templates, the sequential tracking pipeline (Sent → Delivered → Opened → Clicked), the Resend webhook integration, the operational dashboard, and the user experience design decisions behind every email a customer receives.

---

## Table of Contents

1. [The Email Lifecycle Map](#1-the-email-lifecycle-map)
2. [7 Lifecycle Templates](#2-7-lifecycle-templates)
3. [Sequential Tracking Pipeline](#3-sequential-tracking-pipeline)
4. [Webhook Integration](#4-webhook-integration)
5. [Operational Dashboard](#5-operational-dashboard)
6. [User Experience Design](#6-user-experience-design)
7. [Template Architecture](#7-template-architecture)
8. [Trigger Points & Code Paths](#8-trigger-points--code-paths)
9. [Deliverability & Sender Reputation](#9-deliverability--sender-reputation)
10. [Environment & Credentials](#10-environment--credentials)
11. [Testing](#11-testing)
12. [Troubleshooting](#12-troubleshooting)
13. [Appendix A: Future Optimisations](#appendix-a-future-optimisations)
14. [Appendix B: Industry Benchmarks](#appendix-b-industry-benchmarks)

---

## 1. The Email Lifecycle Map

Every TorlyAI user follows a journey from first signup to active subscriber. Each stage has a corresponding email that guides, reassures, and moves them forward.

### 1.1 The User Journey

```
                                   THE TORLYAI EMAIL JOURNEY

 ┌──────────────────────────────────────────────────────────────────────────────┐
 │                                                                              │
 │   SIGNUP                  SUBSCRIBE              TRIAL                       │
 │   ──────                  ─────────              ─────                       │
 │                                                                              │
 │   [1] Welcome ──────────► [2] Subscription ────► [3] Trial Started           │
 │       Email                   Confirmed              Email                   │
 │                                                        │                     │
 │                                                        │  5 days later       │
 │                                                        ▼                     │
 │                                               [4] Trial Ending Soon          │
 │                                                    (2 days left)             │
 │                                                        │                     │
 │                                                        │  2 days later       │
 │                                                        ▼                     │
 │                                 ┌──────── [5] Trial Ended ─────────┐         │
 │                                 │         (decision point)          │         │
 │                                 ▼                                   ▼         │
 │                          [6] Plan Upgraded               User stays on       │
 │                              Email                       current plan        │
 │                                                                              │
 │                                                                              │
 │   AT ANY BILLING POINT:                                                      │
 │   ─────────────────────                                                      │
 │                                                                              │
 │   [7] Payment Failed ──► Retry link ──► Resolved (no email)                  │
 │                                    └──► Still failing (Stripe handles)       │
 │                                                                              │
 └──────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Email Timing Matrix

| # | Email | Trigger | Delay | Priority |
|---|-------|---------|-------|----------|
| 1 | Welcome | User signs up (email/password or OAuth) | Immediate | P0 — first impression |
| 2 | Subscription Confirmed | Stripe `customer.subscription.created` | Immediate | P0 — payment acknowledgement |
| 3 | Trial Started | Stripe subscription with `status: trialing` | Immediate | P0 — sets expectations |
| 4 | Trial Ending Soon | Cron job checks `trial_end` within 2 days | Batch (daily) | P1 — nudge to convert |
| 5 | Trial Ended | Stripe `customer.subscription.updated` (trial → active/cancelled) | Immediate | P1 — conversion moment |
| 6 | Plan Upgraded | Stripe `customer.subscription.updated` (tier change) | Immediate | P0 — celebration |
| 7 | Payment Failed | Stripe `invoice.payment_failed` | Immediate | P0 — revenue recovery |

### 1.3 Key Files

| File | Purpose |
|------|---------|
| `lib/email/templates.ts` | All 7 HTML email templates |
| `lib/email/send.ts` | Centralised `sendEmail()` helper with tracking |
| `lib/email/tracking.ts` | Event logging to `email_events` table |
| `app/api/resend/webhook/route.ts` | Resend webhook receiver |
| `app/api/admin/email-stats/route.ts` | Stats API for dashboard |
| `app/admin/ops/email/page.tsx` | Dashboard server component (admin-only) |
| `components/admin/EmailDashboard.tsx` | Dashboard UI (client component) |
| `app/api/stripe/webhook/route.ts` | Stripe webhook — sends emails 2-7 |
| `app/api/auth/create-profile/route.ts` | Sends welcome email (email/password signup) |
| `app/auth/callback/route.ts` | Sends welcome email (OAuth signup) |
| `supabase/migrations/012_email_events.sql` | Tracking table schema |

---

## 2. 7 Lifecycle Templates

### 2.1 Design Philosophy

All templates follow an **emotional + value** style designed for non-technical visa applicants:

- **Warm, encouraging tone** — "Your visa journey just got clearer" not "Your account was created"
- **Action-oriented** — every email has one clear CTA button
- **Jargon-free** — written for first-time entrepreneurs, not developers
- **Reassurance-heavy** — social proof, AI agent introductions, step-by-step guidance
- **Longer format** — users need context and confidence, not brevity

### 2.2 Template Details

#### [1] Welcome Email

| Field | Value |
|-------|-------|
| **Subject** | `Welcome to TorlyAI, {firstName}!` |
| **Trigger** | Account creation (both email/password and OAuth) |
| **CTA** | "Open TorlyAI" → `https://torly.ai/dashboard` |
| **Key content** | Meet your AI team (6 agents by name), what to do first, social proof |
| **Function** | `welcomeTemplate(firstName: string)` |

**Why it matters:** This is the user's first experience of TorlyAI's voice. It sets the tone for the entire relationship. The email introduces all 6 AI agents by name (Dumbledore, Harry, Hermione, etc.) because naming them makes the product feel alive and memorable — users remember "Hermione does my market research" better than "the research module."

#### [2] Subscription Confirmed

| Field | Value |
|-------|-------|
| **Subject** | `Your {tier} plan is active — let's get started` |
| **Trigger** | Stripe `customer.subscription.created` |
| **CTA** | "Start Your Business Plan" → `https://torly.ai/dashboard` |
| **Key content** | Payment receipt, what's included, feature comparison table, trial notice if applicable |
| **Function** | `subscriptionConfirmedTemplate({ firstName, tier, amount, period, nextBilling, hasTrial })` |

**Design decision:** Includes a feature comparison table (Free vs Premium vs Autopilot) with checkmarks and lock icons. Users who just paid need to see the value gap immediately — it reduces buyer's remorse and prevents early cancellations.

#### [3] Trial Started

| Field | Value |
|-------|-------|
| **Subject** | `Your 7-day Autopilot trial is live — here's how to make the most of it` |
| **Trigger** | Stripe subscription with `status: trialing` |
| **CTA** | "Launch Autopilot Now" → `https://torly.ai/dashboard` |
| **Key content** | What to do in first 24 hours, day-by-day guide, trial end date, what happens after |
| **Function** | `trialStartedTemplate({ firstName, trialEndDate })` |

**Design decision:** Includes a day-by-day guide (Day 1: Set up project, Day 2-3: Discovery, Day 4-5: Draft, Day 6-7: Review). This reduces the #1 trial failure: users who sign up, get overwhelmed, and do nothing. Structured guidance converts "I'll try it later" into "I know what to do right now."

#### [4] Trial Ending Soon

| Field | Value |
|-------|-------|
| **Subject** | `Your Autopilot trial ends in 2 days — don't lose your progress` |
| **Trigger** | Daily cron checks `trial_end` within 48 hours |
| **CTA** | "Keep Autopilot Access" → Autopilot payment link |
| **Key content** | What they'll lose, what they've built so far, upgrade price, testimonial quote |
| **Function** | `trialEndingSoonTemplate({ firstName, trialEndDate })` |

**Design decision:** Uses loss aversion ("don't lose your progress") rather than feature promotion. Behavioural science shows that people are 2x more motivated by avoiding loss than gaining benefit. The email lists specific things they'll lose access to (AI agents, financial modelling, interview prep).

#### [5] Trial Ended

| Field | Value |
|-------|-------|
| **Subject** | `Your Autopilot trial has ended — here's what happens next` |
| **Trigger** | Stripe subscription status changes from `trialing` |
| **CTA** | "Upgrade to Autopilot" → Autopilot payment link |
| **Key content** | What's still available (free tier), what's locked, upgrade path, no pressure tone |
| **Function** | `trialEndedTemplate({ firstName })` |

**Design decision:** The tone is deliberately no-pressure: "There's no rush — your free account is still here." Aggressive post-trial emails cause unsubscribes and negative brand associations. A gentle approach + clear upgrade path converts better over 30 days than a hard sell on day 1.

#### [6] Plan Upgraded

| Field | Value |
|-------|-------|
| **Subject** | `Welcome to {newTier} — your full team is ready` |
| **Trigger** | Stripe subscription updated to higher tier |
| **CTA** | "Meet Your Team" → `https://torly.ai/dashboard` |
| **Key content** | Payment receipt, full feature list, AI team introduction, next steps |
| **Function** | `planUpgradedTemplate({ firstName, newTier, amount, period, nextBilling })` |

**Design decision:** Frames the upgrade as "meeting your team" rather than "you paid more." This reinforces the product's unique value (AI agents as a team) and creates excitement rather than buyer's remorse.

#### [7] Payment Failed

| Field | Value |
|-------|-------|
| **Subject** | `Quick update needed — your payment didn't go through` |
| **Trigger** | Stripe `invoice.payment_failed` |
| **CTA** | "Update Payment Method" → `https://torly.ai/dashboard?billing=update` |
| **Key content** | What happened (no blame), what to do (update card), what's at risk, help contact |
| **Function** | `paymentFailedTemplate({ firstName, amount, retryUrl })` |

**Design decision:** Uses blame-free language ("your payment didn't go through" not "your payment was declined"). Many failed payments are due to expired cards or bank holds — the user isn't at fault. Empathetic tone increases resolution rate by 15-25% vs accusatory language (industry data from Stripe/Chargebee).

### 2.3 Shared Template Components

All templates share these HTML helper functions defined in `templates.ts`:

| Helper | Purpose |
|--------|---------|
| `paragraph(text)` | Consistent paragraph styling (14px, #374151, 20px margin) |
| `infoBox(content)` | Highlighted info block (amber left border, #fffbeb background) |
| `detailTable(rows)` | Key-value table for payment details |
| `quote(text, author)` | Testimonial blockquote with attribution |
| `signoff()` | Standard sign-off with "Warm regards" and reply prompt |

All templates also share:
- **Logo:** `https://torly.ai/torlyai-logo.png` (left-aligned, 110px × 32px)
- **Top bar:** 4px amber gradient (`#f59e0b` → `#fbbf24`)
- **Max width:** 600px (email client standard)
- **Footer:** "TorlyAI by Innovatorly Ltd · London, United Kingdom" with unsubscribe note
- **Font stack:** `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`
- **CTA button:** Amber/amber-600 with 12px 28px padding, rounded corners

---

## 3. Sequential Tracking Pipeline

### 3.1 The Funnel

Every email we send goes through a measurable pipeline:

```
  SENT ──► DELIVERED ──► OPENED ──► CLICKED
  100%      ~98%          ~60%       ~15%
   │                                   │
   │  (negative events)                │
   ├──► BOUNCED (~1%)                  └──► Conversion
   ├──► COMPLAINED (<0.1%)                  (dashboard, payment, etc.)
   └──► DELIVERY_DELAYED (~0.5%)
```

### 3.2 How Events Flow

```
┌───────────────────┐     ┌────────────────────┐     ┌─────────────────────┐
│  sendEmail()      │     │  Resend Platform    │     │  Resend Webhook     │
│  (lib/email/      │     │                     │     │  (/api/resend/      │
│   send.ts)        │     │                     │     │   webhook)          │
│                   │     │                     │     │                     │
│  1. Send via      │────►│  2. Resend delivers │────►│  4. Receive event   │
│     Resend API    │     │     to inbox        │     │     (delivered,     │
│                   │     │                     │     │      opened, etc.)  │
│  3. Log 'sent'    │     │  Events fire as     │     │                     │
│     event to      │     │  recipient interacts│     │  5. Look up original│
│     email_events  │     │                     │     │     'sent' event    │
│                   │     │                     │     │                     │
│  (with emailType, │     │                     │     │  6. Log new event   │
│   userId, subject)│     │                     │     │     to email_events │
└───────────────────┘     └────────────────────┘     └─────────────────────┘
                                                              │
                                                              ▼
                                                     ┌─────────────────────┐
                                                     │  email_events table │
                                                     │  (Supabase)         │
                                                     │                     │
                                                     │  Queried by:        │
                                                     │  /api/admin/        │
                                                     │   email-stats       │
                                                     │       │             │
                                                     │       ▼             │
                                                     │  EmailDashboard     │
                                                     │  (admin UI)         │
                                                     └─────────────────────┘
```

### 3.3 The `email_events` Table

```sql
CREATE TABLE email_events (
  id          uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  email_id    text NOT NULL,          -- Resend's unique email ID (links all events)
  email_type  text NOT NULL,          -- 'welcome', 'trial_started', etc.
  event_type  text NOT NULL,          -- 'sent', 'delivered', 'opened', etc.
  recipient   text NOT NULL,          -- Recipient email address
  user_id     uuid REFERENCES auth.users(id),  -- TorlyAI user ID (if known)
  metadata    jsonb DEFAULT '{}',     -- Click URLs, bounce reasons, etc.
  subject     text,                   -- Email subject line (stored on 'sent')
  created_at  timestamptz DEFAULT now()
);
```

**7 indexes** for dashboard query performance:
- `email_id` — join events for the same email
- `email_type` — filter by template type
- `event_type` — filter by funnel stage
- `recipient` — find all emails to a user
- `user_id` — join with auth system
- `created_at DESC` — recent events first
- `(email_type, event_type)` — composite for funnel aggregation

**RLS:** Service role only (webhooks and server-side code). No direct client access.

### 3.4 Event Metadata Examples

| Event | Metadata |
|-------|----------|
| `clicked` | `{ "click_url": "https://torly.ai/dashboard" }` |
| `bounced` | `{ "bounce_type": "hard", "bounce_message": "550 User not found" }` |
| `complained` | `{ "complaint_type": "abuse" }` |
| `sent` | `{}` (subject stored in `subject` column) |
| `delivered` | `{}` |
| `opened` | `{}` |

---

## 4. Webhook Integration

### 4.1 Resend Webhook Configuration

| Setting | Value |
|---------|-------|
| **Endpoint URL** | `https://torly.ai/api/resend/webhook` |
| **Webhook ID** | Stored in Keychain: `torlyai-resend-webhook-id` |
| **Signing Secret** | Stored in Keychain: `torlyai-resend-webhook-secret` |
| **Events subscribed** | `email.delivered`, `email.opened`, `email.clicked`, `email.bounced`, `email.complained` |

**Note:** `email.sent` is NOT subscribed — we log the 'sent' event directly in `sendEmail()` with richer context (emailType, userId, subject). This avoids duplicate events and ensures we always have the template type.

### 4.2 Webhook Handler Logic

```
POST /api/resend/webhook
  │
  ├── Verify svix headers present (basic guard)
  │
  ├── Parse JSON body
  │
  ├── Map Resend event type → internal event type
  │   (e.g. 'email.delivered' → 'delivered')
  │
  ├── Skip 'sent' events (already logged by sendEmail)
  │
  ├── Look up original email by email_id
  │   → getEmailTypeByResendId(emailId)
  │   → Returns: { emailType, recipient, userId }
  │
  ├── Extract metadata (click URL, bounce reason, etc.)
  │
  └── Log event → logEmailEvent()
```

### 4.3 Webhook Security

Currently using **basic header verification** (checks that svix headers are present). For full cryptographic verification:

```bash
bun add svix
```

Then in the webhook handler:
```typescript
import { Webhook } from 'svix'
const wh = new Webhook(process.env.RESEND_WEBHOOK_SECRET!)
wh.verify(rawBody, { 'svix-id': ..., 'svix-timestamp': ..., 'svix-signature': ... })
```

---

## 5. Operational Dashboard

### 5.1 Access

| Field | Value |
|-------|-------|
| **URL** | `https://torly.ai/admin/ops/email` |
| **Auth** | Supabase session + admin email check |
| **Admin list** | `ADMIN_EMAILS` env var (default: `jasonxu05@gmail.com`) |
| **Fallback** | Redirects to `/dashboard` if not admin |

### 5.2 Dashboard Components

The dashboard (`components/admin/EmailDashboard.tsx`) shows four sections:

#### 5.2.1 KPI Cards (Top Row)

| Card | Metric | Calculation |
|------|--------|-------------|
| **Sent** | Total emails sent | Count of `event_type = 'sent'` |
| **Delivered** | Delivery rate | `delivered / sent × 100` |
| **Opened** | Open rate | `opened / delivered × 100` |
| **Clicked** | Click rate | `clicked / opened × 100` |
| **Bounced** | Bounce rate | `bounced / sent × 100` |

#### 5.2.2 Sequential Funnel (Per Email Type)

For each of the 7 email types, a horizontal bar chart shows the funnel:

```
Welcome
  Sent        ████████████████████████████████  120
  Delivered   ██████████████████████████████    118
  Opened      ████████████████████              86
  Clicked     ████████                          34
```

Bars are colour-coded: blue (sent), green (delivered), amber (opened), purple (clicked).

#### 5.2.3 Daily Volume Chart

A line/bar chart showing emails sent per day over the selected period. Useful for spotting send spikes and correlating with marketing activities.

#### 5.2.4 Recent Events Table

| Column | Content |
|--------|---------|
| Time | Relative timestamp ("2 min ago") |
| Type | Email template type (colour-coded badge) |
| Event | Event stage (colour-coded: green=delivered, amber=opened, red=bounced) |
| Recipient | Email address |
| Subject | Email subject line |

Shows the 50 most recent events. Useful for real-time monitoring after a campaign or feature launch.

#### 5.2.5 Setup Checklist

Displays configuration status:
- Resend API key configured
- Webhook endpoint active
- Resend webhook secret set
- Admin dashboard accessible

### 5.3 Period Selector

The dashboard supports 4 time ranges: **7 days**, **14 days**, **30 days**, **90 days**. Default is 30 days.

### 5.4 Stats API

**Endpoint:** `GET /api/admin/email-stats?days=30`

**Auth:** Admin API key (`ADMIN_API_KEY` header) OR Supabase session with admin email.

**Response shape:**
```json
{
  "funnel": {
    "welcome": { "sent": 50, "delivered": 49, "opened": 35, "clicked": 12, "bounced": 1, "complained": 0 },
    "subscription_confirmed": { ... },
    ...
  },
  "totals": { "sent": 200, "delivered": 196, "opened": 140, "clicked": 55, "bounced": 3, "complained": 0 },
  "recent": [ { "id": "...", "email_type": "welcome", "event_type": "opened", ... } ],
  "daily": [ { "date": "2026-03-10", "count": 15 }, ... ]
}
```

---

## 6. User Experience Design

### 6.1 Writing Principles

Every email follows these principles, specifically tuned for non-technical UK visa applicants:

| Principle | How it's applied |
|-----------|-----------------|
| **Empathy first** | Acknowledge the emotional weight of a visa application before pitching features |
| **Simple language** | No jargon, no acronyms (write "Innovator Founder Visa" not "IFV" on first mention) |
| **One clear action** | Every email has exactly one CTA button — no decision paralysis |
| **Social proof** | Include user testimonials or success statistics where natural |
| **Loss aversion** | For trial emails, frame around what they'll lose, not what they'll gain |
| **Blame-free** | Payment failure emails never blame the user — "didn't go through" not "was declined" |
| **Reply-friendly** | Sign-off says "Simply reply to this email — a real person will get back to you" |

### 6.2 Emotional Arc

The 7 emails form an emotional narrative:

```
[1] Welcome       → Excitement + confidence ("you've taken the first step")
[2] Subscribed    → Validation + anticipation ("great choice, here's what's ahead")
[3] Trial Start   → Energy + guidance ("here's your day-by-day plan")
[4] Trial Ending  → Urgency + support ("don't lose your progress")
[5] Trial Ended   → Respect + patience ("no rush, we're here when you're ready")
[6] Upgraded      → Celebration + momentum ("your full team is ready")
[7] Payment Fail  → Empathy + urgency ("quick fix, we've got you")
```

### 6.3 CTA Strategy

| Email | CTA Text | CTA URL | Why this CTA |
|-------|----------|---------|--------------|
| Welcome | "Open TorlyAI" | `/dashboard` | Low friction — just explore |
| Subscribed | "Start Your Business Plan" | `/dashboard` | Action-oriented — convert excitement to work |
| Trial Started | "Launch Autopilot Now" | `/dashboard` | Urgency — use what you have |
| Trial Ending | "Keep Autopilot Access" | Payment link | Direct conversion — time pressure |
| Trial Ended | "Upgrade to Autopilot" | Payment link | Recovery — but no-pressure tone |
| Upgraded | "Meet Your Team" | `/dashboard` | Delight — personalise the product |
| Payment Failed | "Update Payment Method" | `/dashboard?billing=update` | Resolution — fix the problem |

### 6.4 AI Agent Introductions

The Welcome and Upgraded emails introduce TorlyAI's 6 AI agents:

| Agent | Role shown in email |
|-------|-------------------|
| **Dumbledore** | Strategic advisor — shapes your vision |
| **Harry** | Discovery guide — explores your idea |
| **Hermione** | Research analyst — handles market research |
| **Kingsley** | Compliance expert — ensures visa requirements |
| **Dobby** | Personal assistant — formatting and support |
| **McGonagall** | Project coordinator — keeps everything on track |

This humanises the AI and helps users understand what each agent does before they even open the app.

---

## 7. Template Architecture

### 7.1 Inline CSS Only

Email clients (Gmail, Outlook, Yahoo, Apple Mail) have wildly different HTML/CSS support:

| Feature | Gmail | Outlook | Apple Mail |
|---------|-------|---------|------------|
| `<style>` block | Partially | Stripped | Yes |
| Flexbox | No | No | Yes |
| Grid | No | No | Yes |
| `border-radius` | Yes | No | Yes |
| `background-image` | Yes | No | Yes |
| Inline styles | Yes | Yes | Yes |

**Our approach:** 100% inline styles. Every element has its own `style=""` attribute. This guarantees consistent rendering across all email clients.

### 7.2 Table-Based Layout

```html
<table role="presentation" width="100%" cellpadding="0" cellspacing="0" style="max-width:600px;margin:0 auto;">
  <tr>
    <td style="padding:32px 24px;">
      <!-- Content goes here -->
    </td>
  </tr>
</table>
```

Why tables? They're the only layout primitive that works consistently across all email clients, including Outlook (which uses Word's rendering engine).

### 7.3 Shared Constants

```typescript
const LOGO = 'https://torly.ai/torlyai-logo.png'
const DASHBOARD = 'https://torly.ai/dashboard'
const AUTOPILOT_PAYMENT_LINK = 'https://buy.stripe.com/00wcN4eSmcaa5v61MleQM02'
```

The Autopilot payment link goes to Stripe Checkout at the £3,000 full list price. Promo codes (LAUNCH, VIP30-xxx) can be applied at checkout to reduce the price.

---

## 8. Trigger Points & Code Paths

### 8.1 Welcome Email (Two Paths)

**Path A — Email/Password Signup:**
```
User submits signup form
  → Supabase creates auth.user
  → Client calls POST /api/auth/create-profile
  → route.ts creates public.users row
  → sendEmail({ emailType: 'welcome', userId: user.id })
```

**Path B — OAuth Signup (Google):**
```
User clicks "Sign in with Google"
  → Supabase handles OAuth flow
  → Redirect to GET /auth/callback
  → callback/route.ts creates public.users row
  → sendEmail({ emailType: 'welcome', userId: data.user.id })
```

Both paths use the same `welcomeTemplate()` function and `sendEmail()` helper, ensuring consistent email content regardless of signup method.

### 8.2 Subscription Emails (Stripe Webhook)

All subscription-related emails (2-7) are sent from `app/api/stripe/webhook/route.ts`:

```
Stripe fires webhook event
  → POST /api/stripe/webhook
  → Verify signature (STRIPE_WEBHOOK_SECRET)
  → Route by event type:

  checkout.session.completed
    → subscriptionConfirmedTemplate() + sendEmail()

  customer.subscription.created (with trial)
    → trialStartedTemplate() + sendEmail()

  customer.subscription.updated
    → If trial ended: trialEndedTemplate()
    → If tier changed: planUpgradedTemplate()

  invoice.payment_failed
    → paymentFailedTemplate() + sendEmail()
```

### 8.3 Trial Ending Soon (Cron)

```
Daily cron job (Vercel Cron or external)
  → Query Supabase: users where trial_end BETWEEN now AND now + 2 days
  → For each user: trialEndingSoonTemplate() + sendEmail()
```

**Note:** The cron trigger is defined in the Stripe webhook handler — when a subscription with a trial is detected, the `trial_end` date is stored in the `users` table for the cron to query.

---

## 9. Deliverability & Sender Reputation

### 9.1 Current Configuration

| Setting | Value | Status |
|---------|-------|--------|
| **Sending domain** | `torly.ai` | Verified in Resend |
| **FROM address** | `TorlyAI <hello@torly.ai>` | Reply-friendly |
| **SPF** | `v=spf1 include:resend.com ~all` | Configured |
| **DKIM** | Resend-managed | Configured |
| **DMARC** | Not yet configured | Recommended |
| **Subdomain** | Not configured (requires Resend Pro) | Recommended |
| **Region** | Ireland (eu-west-1) | Matches UK user base |

### 9.2 FROM Address Decision

Changed from `noreply@torly.ai` to `hello@torly.ai` because:

1. **Resend recommendation:** "no-reply" addresses signal to spam filters that you don't want engagement
2. **User trust:** A reply-friendly address encourages users to ask questions
3. **Deliverability:** Gmail and Outlook give higher sender scores to reply-enabled addresses
4. **Support funnel:** Replies go to the team — no need for a separate support channel yet

### 9.3 Domain Matching

All URLs in email templates use `torly.ai` to match the sending domain. This is critical because:

- **Spam filters** check if link domains match the sender domain
- Mismatched domains (e.g., sending from `torly.ai` with links to `innovatorly.ai`) reduce deliverability
- The only exception is `buy.stripe.com` (Stripe checkout) — this is unavoidable and expected by spam filters

### 9.4 Deliverability Checklist

| Check | Status | Impact |
|-------|--------|--------|
| SPF record | Done | Prevents spoofing |
| DKIM signing | Done | Proves email authenticity |
| DMARC policy | TODO | Tells receivers how to handle failures |
| FROM matches domain | Done | Avoids spam flags |
| No URL mismatches | Done | Avoids phishing flags |
| Reply-friendly address | Done | Improves sender score |
| Low bounce rate | Monitoring | <2% is target |
| Low complaint rate | Monitoring | <0.1% is target |

---

## 10. Environment & Credentials

### 10.1 Environment Variables

| Variable | Location | Purpose |
|----------|----------|---------|
| `RESEND_API_KEY` | Vercel + `.env.local` | Resend SDK authentication |
| `RESEND_FROM_EMAIL` | Vercel + `.env.local` | Sender address (`TorlyAI <hello@torly.ai>`) |
| `RESEND_WEBHOOK_SECRET` | Vercel + `.env.local` | Webhook signature verification |
| `ADMIN_EMAILS` | Vercel | Comma-separated admin emails for dashboard access |
| `ADMIN_API_KEY` | Vercel | Optional API key for stats endpoint |

### 10.2 macOS Keychain

| Service | Account | What it stores |
|---------|---------|---------------|
| `torlyai-resend-api-key` | `torlyai` | Resend API key |
| `torlyai-resend-webhook-secret` | `torlyai` | Webhook signing secret |
| `torlyai-resend-webhook-id` | `torlyai` | Webhook endpoint ID |

```bash
# Retrieve any credential
security find-generic-password -s "torlyai-resend-webhook-secret" -a "torlyai" -w
```

---

## 11. Testing

### 11.1 Send All 7 Test Emails

```bash
cd torlyAI && npx tsx scripts/send-test-emails.ts
```

This script imports the production templates directly and sends all 7 to `jasonxu05@gmail.com` with realistic sample data. There's a 600ms delay between sends to avoid rate limiting.

### 11.2 Test the Webhook Locally

```bash
# Install Resend CLI (if needed)
brew install resend/tap/resend

# Forward webhooks to localhost
resend webhook forward --to http://localhost:3000/api/resend/webhook
```

### 11.3 Test the Dashboard

1. Log in to `http://localhost:3000` with an admin email
2. Navigate to `/admin/ops/email`
3. Verify KPI cards, funnel charts, and recent events load

### 11.4 Test the Stats API

```bash
curl http://localhost:3000/api/admin/email-stats?days=30 \
  -H "Cookie: <your-session-cookie>"
```

---

## 12. Troubleshooting

### Webhook events not appearing in dashboard

1. **Check Resend dashboard** → Webhooks → see if events are being sent
2. **Check Vercel logs** → filter for `[resend-webhook]`
3. **Verify env var** → `RESEND_WEBHOOK_SECRET` must be set on Vercel
4. **Check email_events table** → run `SELECT * FROM email_events ORDER BY created_at DESC LIMIT 10` in Supabase SQL Editor

### Dashboard shows no data

1. **Are you logged in?** — Must be signed in with an admin email
2. **Are there events?** — Check `email_events` table has rows
3. **Is the API working?** — Try `/api/admin/email-stats?days=30` directly
4. **Browser console** — Check for fetch errors

### Open tracking seems low

Resend tracks opens via a tracking pixel. Some factors reduce accuracy:
- **Apple Mail Privacy Protection** — blocks tracking pixels (doesn't load them)
- **Corporate email** — many companies strip tracking pixels
- **Gmail image proxy** — caches images, may not trigger pixel for repeat opens

**Expect:** Real open rates are 10-30% higher than tracked rates.

### Emails landing in spam

1. Run [mail-tester.com](https://www.mail-tester.com) — send a test email, get a score
2. Check SPF: `dig TXT torly.ai | grep spf`
3. Check DKIM: verify in Resend dashboard → Domains → torly.ai
4. Set up DMARC: add TXT record `_dmarc.torly.ai` with `v=DMARC1; p=none; rua=mailto:dmarc@torly.ai`

---

## Appendix A: Future Optimisations

### A.1 High Priority (Next Sprint)

| Optimisation | Effort | Impact | Details |
|-------------|--------|--------|---------|
| **DMARC policy** | 30 min | High | Add `_dmarc.torly.ai` TXT record. Start with `p=none` (monitor), then move to `p=quarantine` after 2 weeks of clean reports. Prevents domain spoofing and improves Gmail/Outlook trust. |
| **Full Svix verification** | 1 hour | Medium | Install `svix` package, implement `Webhook.verify()` in webhook handler. Currently we only check headers are present — full cryptographic verification prevents forged webhook events. |
| **React Email templates** | 4-6 hours | Medium | Migrate from raw HTML strings to `@react-email/components`. Benefits: type-safe, testable, preview in browser with `email dev`, component reuse. |
| **Automated trial-ending-soon cron** | 2 hours | High | Set up Vercel Cron (or `cron.org`) to query users with `trial_end` within 48 hours and send email #4. Currently this is a manual trigger. |

### A.2 Medium Priority (1-2 Months)

| Optimisation | Effort | Impact | Details |
|-------------|--------|--------|---------|
| **Subdomain isolation** (`send.torly.ai`) | 1 hour + DNS | Medium | Requires Resend Pro ($20/mo). Isolates transactional email reputation from future marketing emails. Worth it when sending >1,000 emails/month or adding broadcast emails. |
| **Onboarding drip sequence** | 8-12 hours | High | 5-email sequence for new free-tier users (see Section A.5). Would be TorlyAI's biggest conversion lever after the product itself. |
| **A/B testing framework** | 4-6 hours | Medium | Split test subject lines and CTA text. Store variant in `metadata` column, compare conversion rates in dashboard. Start with welcome email subject line (highest volume). |
| **Bounce handling automation** | 2-3 hours | Medium | On hard bounce: mark user's email as invalid in `users` table, suppress future sends. Prevents repeated bounces from damaging sender reputation. |
| **Click heatmap per template** | 3-4 hours | Medium | Aggregate `clicked` events by `click_url` per email type. Shows which CTAs users actually click. Add to dashboard as a new section. |
| **User-level email timeline** | 3-4 hours | Medium | In the admin dashboard, add ability to look up a specific user and see all emails they've received + their engagement. Useful for customer support. |

### A.3 Low Priority (3-6 Months)

| Optimisation | Effort | Impact | Details |
|-------------|--------|--------|---------|
| **Broadcast email system** | 1-2 weeks | High | Use Resend Audiences for segmented broadcasts (product updates, case studies). Requires CAN-SPAM compliance (unsubscribe link, physical address). Only start when >500 active users. |
| **Smart send timing** | 4-6 hours | Low-Medium | Analyse open times to find optimal send windows per timezone. UK users likely open most during 8-10am GMT. Implement with Resend's `scheduledAt` parameter. |
| **Email preference centre** | 1 week | Medium | Let users choose which emails they receive. Required for GDPR compliance when adding marketing emails. Build as a page at `/settings/email-preferences`. |
| **Engagement scoring** | 3-4 hours | Medium | Score users by email engagement (opens, clicks) to identify at-risk users (low engagement → likely to churn) and power users (high engagement → upsell candidates). |
| **Re-engagement campaign** | 4-6 hours | Medium | For users who haven't logged in for 30+ days: send a "We miss you" email with a summary of what they've built and what's new. Only send once — don't spam inactive users. |
| **Internationalisation** | 2-3 weeks | Low | Translate email templates to other languages (Mandarin, Hindi, Arabic — top UK visa applicant languages). Use `Accept-Language` or user preference to select template. |

### A.4 Architecture Improvements

| Improvement | Details |
|-------------|---------|
| **Email queue** | Currently emails are sent inline during API requests. For high-volume scenarios, add a queue (Vercel background functions or a dedicated queue service) to decouple sending from request handling. |
| **Template versioning** | Store template version in `email_events` metadata. When you A/B test or redesign templates, this lets you compare performance across versions. |
| **Resend tags** | Add `tags: [{ name: 'type', value: emailType }]` to all `resend.emails.send()` calls. This enables filtering in Resend's own dashboard without querying your database. |
| **Webhook retry handling** | Resend retries failed webhooks for up to 3 days. Ensure the handler is idempotent (use `email_id + event_type` as a unique key to prevent duplicate inserts). |
| **Dashboard caching** | The stats API queries `email_events` on every request. For high-volume scenarios, add Redis or in-memory caching with a 5-minute TTL. |

### A.5 Proposed Onboarding Drip Sequence

A 5-email sequence for new free-tier users who haven't upgraded:

| # | Timing | Subject | Content | Goal |
|---|--------|---------|---------|------|
| 1 | Day 0 | Welcome (already built — email #1) | Meet your AI team, first steps | Activation |
| 2 | Day 2 | "Did you try the idea discovery?" | Feature spotlight: Harry guides brainstorming | Feature adoption |
| 3 | Day 5 | "{Name}, here's what other founders built" | Case study: real user's BP journey, before/after | Social proof |
| 4 | Day 10 | "Your free plan has done a lot — imagine what Autopilot could do" | Side-by-side comparison, usage stats if available | Natural upsell |
| 5 | Day 21 | "Quick question about your visa application" | Personal tone from "Jason at TorlyAI", ask about their progress | Human connection |

**Implementation notes:**
- Requires a `last_email_sequence_step` column in `users` table
- Cron job runs daily, checks each user's signup date and sequence progress
- Users who upgrade at any point exit the sequence
- Users who unsubscribe are suppressed

### A.6 Suggested Dashboard Enhancements

| Enhancement | Priority | Details |
|-------------|----------|---------|
| **Conversion attribution** | High | Track which email led to a subscription upgrade. When a user clicks a payment link in an email and subscribes within 24 hours, attribute the conversion to that email type. |
| **Funnel drop-off alerts** | Medium | If delivery rate drops below 95% or bounce rate exceeds 3%, send a Slack notification. Early warning for deliverability issues. |
| **Export to CSV** | Low | Add a "Download CSV" button for the events table. Useful for offline analysis or sharing with stakeholders. |
| **Comparison mode** | Low | Compare two time periods side-by-side (e.g., this week vs last week). Useful for measuring the impact of template changes. |

---

## Appendix B: Industry Benchmarks

### B.1 Email Performance Benchmarks

| Metric | SaaS Average | AI/Tech Startup | TorlyAI Target |
|--------|-------------|-----------------|----------------|
| **Delivery rate** | 97% | 98% | >98% |
| **Open rate** (transactional) | 70% | 80% | >75% |
| **Open rate** (triggered) | 35% | 45% | >40% |
| **Click rate** | 3-5% | 5-8% | >5% |
| **Bounce rate** | 2% | 1% | <1.5% |
| **Spam complaint** | 0.1% | 0.05% | <0.1% |
| **Unsubscribe** (marketing) | 0.5% | 0.3% | <0.3% |

### B.2 Revenue Impact Benchmarks

| Metric | Industry Average | TorlyAI Goal |
|--------|-----------------|--------------|
| **Trial → paid conversion** | 15-25% | >20% |
| **Payment failure recovery** | 50-70% | >60% |
| **Dunning email response time** | 48 hours | <24 hours |
| **Churn reduction from trial emails** | 10-15% | >12% |

### B.3 Email Type Performance Expectations

| Email Type | Expected Open Rate | Expected Click Rate | Notes |
|------------|-------------------|--------------------:|-------|
| Welcome | 80-90% | 30-40% | Highest engagement — user just signed up |
| Subscription Confirmed | 85-95% | 20-30% | User checking their receipt |
| Trial Started | 70-80% | 25-35% | High intent — wants to use trial |
| Trial Ending Soon | 60-70% | 15-25% | Urgency drives opens |
| Trial Ended | 50-60% | 10-15% | Lower — some users have already decided |
| Plan Upgraded | 80-90% | 25-35% | Celebration — user is happy |
| Payment Failed | 70-80% | 40-50% | Highest click rate — user needs to fix something |

---

*This cookbook documents the email lifecycle system as of March 12, 2026. For the original Resend setup and contact form emails, see [Resend Email Cookbook](./resend-email-cookbook.md). For payment links and promo codes, see [VIP30 Payment Links Cookbook](./vip30-payment-links-cookbook.md).*
