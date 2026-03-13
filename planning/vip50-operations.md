# VIP50 Campaign Operations Dashboard

**Campaign:** VIP50 Premium Trial Invitation
**Start Date:** 2026-03-12
**End Date:** 2026-03-25
**Owner:** Jason
**Status:** Active (Day 1)
**Last Updated:** 2026-03-13

---

## Campaign Health (Updated Daily)

| Metric | Target | Current (Day 1) | Status |
|--------|--------|-----------------|--------|
| Emails sent | 21 | 21 | Done |
| Email delivery rate | >95% | 100% | Done |
| Email open rate | >40% | 0% | Tracking issue |
| Email click rate | >15% | 0% | Tracking issue |
| VIP50 codes redeemed | 8-10 | 1 | In Progress |
| Desktop downloads | 6-8 | 0 | Pending |
| Active Autopilot trials | 6-8 | 0 | Pending |
| Trial to Paid conversions | 4-6 | 0 | Pending |

> **Note (Day 1):** Open/click rates show 0% because Resend is only sending `email.delivered` webhook events — no `email.opened` or `email.clicked` events have been fired. Needs investigation in Resend tracking settings.

---

## Code Assignment Tracker

### Priority 1 — Engaged Users (10)

| # | Code | User | Email | Status | Sent | Opened | Clicked | Redeemed | Downloaded | Notes |
|---|------|------|-------|--------|------|--------|---------|----------|------------|-------|
| 1 | VIP50-06CB | Ranjit Kumar | geekyranjit9@gmail.com | Sent | Mar 12 | — | — | — | — | 5 assessments |
| 2 | VIP50-0FCB | Anshul Dixit | anshuldixit799@gmail.com | Sent | Mar 12 | — | — | — | — | 3 assessments |
| 3 | VIP50-2A12 | Sahufan Kariapper | spritnoc@gmail.com | Sent | Mar 12 | — | — | — | — | 3 assessments |
| 4 | VIP50-2DFB | Suyash Gangurde | suyashgangurde3@gmail.com | Sent | Mar 12 | — | — | — | — | 3 assessments |
| 5 | VIP50-2EBD | Rohan Thakur | rohan.thakur@hotmail.com | Sent | Mar 12 | — | — | — | — | 1 assessment |
| 6 | VIP50-306C | Augusta Okechukwu | chiamakaugusta@gmail.com | Sent | Mar 12 | — | — | — | — | 1 assessment |
| 7 | VIP50-3280 | Virbyze Ventures | virbyze@gmail.com | Sent | Mar 12 | — | — | — | — | 1 assessment |
| 8 | VIP50-3B96 | Mayowa | mayorlan@hotmail.com | Redeemed | Mar 12 | — | — | Mar 13 | — | 1 assessment |
| 9 | VIP50-4217 | MD Atahar Ali Shek | ataherali007@gmail.com | Sent | Mar 12 | — | — | — | — | 1 assessment |
| 10 | VIP50-45CA | Venkatesh Palathirdhapu | palathirdhapuvenkatesh@gmail.com | Sent | Mar 12 | — | — | — | — | 1 assessment |

### Priority 2 — Dormant Users (7)

| # | Code | User | Email | Status | Sent | Opened | Clicked | Redeemed | Downloaded | Notes |
|---|------|------|-------|--------|------|--------|---------|----------|------------|-------|
| 11 | VIP50-49E9 | Shaffat Shahriar | shaffatshah@gmail.com | Sent | Mar 12 | — | — | — | — | Never assessed |
| 12 | VIP50-5916 | Sylvanus | joyiscomingsylva@gmail.com | Sent | Mar 12 | — | — | — | — | Never assessed |
| 13 | VIP50-5BF5 | Philip Xavier Diraviam | philipx22@gmail.com | Sent | Mar 12 | — | — | — | — | Never assessed |
| 14 | VIP50-5EE4 | Emmanuel Shiawoya | emmanuelshiawoya@gmail.com | Sent | Mar 12 | — | — | — | — | Never assessed |
| 15 | VIP50-5FBF | Peter Opute | pet.opute@gmail.com | Sent | Mar 12 | — | — | — | — | Never assessed |
| 16 | VIP50-618B | Shawn Sequeira | shawntug16@gmail.com | Sent | Mar 12 | — | — | — | — | Never assessed |
| 17 | VIP50-62AF | joan | silvermarislogistics@gmail.com | Sent | Mar 12 | — | — | — | — | Never assessed |

### Consultation Follow-ups (4) — Added 2026-03-13

| # | Code | User | Email | Status | Sent | Opened | Clicked | Redeemed | Downloaded | Notes |
|---|------|------|-------|--------|------|--------|---------|----------|------------|-------|
| 18 | VIP50-CF01 | Maf | mayouf@gmail.com | Sent | Mar 13 | — | — | — | — | LinkedIn consultation, missed call |
| 19 | VIP50-CF02 | Adi Talmor | aditalmor2@gmail.com | Sent | Mar 13 | — | — | — | — | LinkedIn consultation, missed call |
| 20 | VIP50-CF03 | Wen Y | au4xj3@gmail.com | Sent | Mar 13 | — | — | — | — | LinkedIn consultation, missed call |
| 21 | VIP50-CF04 | Olayinka Ayodele | ylinkslope5900@yahoo.com | Sent | Mar 13 | — | — | — | — | LinkedIn consultation, missed call |

**Status key:** Pending -> Sent -> Opened -> Clicked -> Redeemed -> Downloaded -> Active Trial -> Paid

---

## Execution Timeline

### Pre-Launch Checklist
- [x] Plausible script injected in `app/layout.tsx`
- [x] UTM params added to email templates
- [x] Download click tracking added
- [x] Payment success tracking added
- [x] Promo code logging in webhook
- [x] Test email sent to founder account
- [x] Payment link tested with VIP50 code
- [x] Email content finalized (Option C: Behind the Scenes for VIP, Version C: Personal Note for consultation)
- [x] All 21 personalized links generated
- [x] Resend webhook URL fixed (trailing slash issue causing 308 redirects on POST)
- [x] Resend webhook svix header check removed (was blocking all events)
- [x] Campaign detail page deployed at `/admin/ops/campaigns/vip50`

### Day 0 — Launch (2026-03-12)
- [x] Email 1 sent to Priority 1 (10 engaged users) — via manual cron trigger
- [x] Email 1 sent to Priority 2 (7 dormant users) — via manual cron trigger
- [x] Resend delivery confirmed — 17/17 delivered
- [x] Dashboard updated with send status
- [x] Resend webhook events replayed (35 failed events from pre-fix)

### Day 1 — Monitor (2026-03-13)
- [x] 4 consultation follow-up users added (Maf, Adi Talmor, Wen Y, Olayinka Ayodele)
- [x] Consultation emails sent — 4/4 delivered (Version C: personal apology template)
- [x] 4 new Stripe promo codes created (VIP50-CF01 to CF04)
- [x] Check Resend for opens/clicks — **0 opens, 0 clicks** (tracking issue: only `email.delivered` webhooks firing)
- [x] Check Stripe for redemptions — **1 redeemed** (Mayowa, VIP50-3B96)
- [x] Dashboard updated: consultation users added to API + Campaign Log section deployed
- [ ] **ACTION:** Investigate Resend open/click tracking settings

### Day 3 — Follow-up (2026-03-15)
- [ ] Cron auto-sends Stage 2 to non-redeemers at 9 AM UTC
- [ ] Verify cron execution (check email_events for new `vip50_followup` sent events)
- [ ] Update dashboard
- [ ] Note any replies received

### Day 5 — Mid-campaign Review (2026-03-17)
- [ ] Review overall funnel metrics
- [ ] Identify users who clicked but didn't redeem (follow up personally?)
- [ ] Check trial users' desktop activity (any support needed?)

### Day 7 — Last Chance (2026-03-19)
- [ ] Cron auto-sends Stage 3 to remaining non-redeemers at 9 AM UTC
- [ ] Decision point: skip Stage 3 if ≤2 non-redeemers remain
- [ ] Update dashboard

### Day 10 — Trial Check-in (2026-03-22)
- [ ] Autopilot trials ending in ~4 days
- [ ] Send personal check-in to active trial users: "How are you finding TorlyAI?"
- [ ] Prep upgrade messaging

### Day 14 — Campaign Wrap (2026-03-26)
- [ ] Final metrics snapshot
- [ ] Calculate: emails sent -> opened -> clicked -> redeemed -> downloaded -> trial active -> paid
- [ ] Write campaign retrospective (use Campaign Log as data source)
- [ ] P1 vs P2 comparison, consultation segment analysis
- [ ] Identify learnings for next campaign
- [ ] Archive unused VIP50 codes for future use

---

## Data Collection Commands

### Resend (Email Metrics)
Check Resend dashboard: https://resend.com/emails
Filter by domain: torly.ai, date range: campaign period

### Stripe (Code Redemptions)
```bash
STRIPE_LIVE_KEY=$(security find-generic-password -a torlyai -s STRIPE_SECRET_KEY -w)

# All VIP50 codes and their redemption status
stripe promotion_codes list -d "coupon=jGyXzGXS" -d "limit=50" --api-key "$STRIPE_LIVE_KEY" -c

# Active trialing subscriptions
stripe subscriptions list -d "status=trialing" --api-key "$STRIPE_LIVE_KEY" -c

# Recent successful payments
stripe invoices list -d "status=paid" -d "limit=20" --api-key "$STRIPE_LIVE_KEY" -c
```

### Supabase (User Activity)
```sql
-- Active trials
SELECT u.email, u.full_name, s.status, s.trial_end, s.created_at
FROM subscriptions s JOIN users u ON u.id = s.user_id
WHERE s.tier = 'premium' AND s.status = 'trialing'
ORDER BY s.created_at DESC;

-- Desktop licenses
SELECT u.email, dl.plan, dl.status, dl.activated_at
FROM desktop_licenses dl JOIN users u ON u.id = dl.user_id
ORDER BY dl.activated_at DESC;

-- New user evaluations (post-campaign activity)
SELECT u.email, ue.skill_name, ue.created_at
FROM user_evaluations ue JOIN users u ON u.id = ue.user_id
WHERE ue.created_at > '2026-03-11'
ORDER BY ue.created_at DESC;
```

### Plausible (Website Behavior)
Key pages to monitor:
- /pricing (viewed pricing page)
- /download (reached download page)
- /auth/payment-success (completed payment)
Custom events:
- Desktop Download Clicked
- Subscription Linked
