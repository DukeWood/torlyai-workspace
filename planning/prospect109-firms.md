# Prospect109 Firms Analysis & Engagement Recommendations

**Date:** March 12, 2026
**Author:** Jason Xu + Claude
**Status:** Ready for execution
**Data source:** `~/.torlyai/prospects/prospects.db` (109 firms)

---

## 1. Data Overview

### 1.1 Summary

| Metric | Value |
|--------|-------|
| Total firms | 109 |
| Tier 1 (High Priority) | 10 (9.2%) |
| Tier 2 (Medium Priority) | 14 (12.8%) |
| Tier 3 (Outreach Pool) | 85 (78.0%) |
| Data sources | 2 active (manual + SRA) |
| LinkedIn enrichment | 61/109 (56%) |

### 1.2 Source Breakdown

| Source | Count | Description |
|--------|-------|-------------|
| Manual | 42 | Hand-verified from research — includes all Tier 1 and Tier 2 firms |
| SRA Register | 67 | Automated scrape of SRA immigration solicitors — all Tier 3 |

**Pending sources (not yet scraped):**

| Source | Est. Firms | Blocker |
|--------|-----------|---------|
| IAA Adviser Finder | ~1,000+ | Salesforce LWC requires `--headful` Playwright |
| Law Society FAS | ~1,000+ | Cloudflare JS challenge requires `--headful` |

### 1.3 Tier Definitions

| Tier | Criteria | Count |
|------|----------|-------|
| **Tier 1** | Hand-verified IFV specialists. Named key contacts, direct phone/email. Known to actively handle Innovator Founder Visa applications. | 10 |
| **Tier 2** | Known immigration firms with some IFV relevance. Contact details available but not always a named individual. | 14 |
| **Tier 3** | SRA-registered immigration solicitors. May or may not handle IFV. Contact details vary in completeness. | 85 |

---

## 2. Contact Completeness Analysis

### 2.1 By Tier

| Tier | Has Email | Has Phone | Has Website | Has LinkedIn | Has Named Contact |
|------|-----------|-----------|-------------|-------------|-------------------|
| **Tier 1** (10) | 9 (90%) | 9 (90%) | 8 (80%) | 7 (70%) | 10 (100%) |
| **Tier 2** (14) | 13 (93%) | 10 (71%) | 11 (79%) | 9 (64%) | 5 (36%) |
| **Tier 3** (85) | 49 (58%) | 40 (47%) | 52 (61%) | 45 (53%) | 0 (0%) |

### 2.2 Readiness Assessment

| Tier | Outreach Readiness | Key Gap |
|------|-------------------|---------|
| **Tier 1** | ✅ High — 90%+ contact completeness, named contacts available | Minor: 1 firm missing email, 1 missing phone |
| **Tier 2** | ✅ Medium-High — good email coverage, phone gaps in 29% | Need: named contacts for 64% of firms |
| **Tier 3** | ⚠️ Low-Medium — 42% missing email, 53% missing phone | Need: significant enrichment before mass outreach |

### 2.3 LinkedIn Coverage

| LinkedIn Status | Count | Percentage |
|----------------|-------|------------|
| Has LinkedIn URL | 61 | 56% |
| No LinkedIn URL | 48 | 44% |

LinkedIn enrichment used slug-based URL guessing with HEAD request validation. The 44% without LinkedIn either have non-standard company page names or no LinkedIn presence. Manual lookup recommended for Tier 1/2.

---

## 3. Regional Distribution

### 3.1 By Region

| Region | Tier 1 | Tier 2 | Tier 3 | Total | % of Total |
|--------|--------|--------|--------|-------|------------|
| **London** | 6 | 8 | 38 | 52 | 47.7% |
| **Yorkshire** | 1 | 1 | 8 | 10 | 9.2% |
| **West Midlands** | 1 | 1 | 7 | 9 | 8.3% |
| **North West** | 1 | 2 | 6 | 9 | 8.3% |
| **South West** | 0 | 0 | 5 | 5 | 4.6% |
| **East Midlands** | 0 | 0 | 5 | 5 | 4.6% |
| **Scotland** | 0 | 1 | 4 | 5 | 4.6% |
| **East** | 0 | 0 | 4 | 4 | 3.7% |
| **North East** | 0 | 0 | 3 | 3 | 2.8% |
| **Wales** | 0 | 0 | 3 | 3 | 2.8% |
| **National** | 1 | 1 | 2 | 4 | 3.7% |

### 3.2 Regional Insights

- **London dominates** (48%) — expected, as the IFV ecosystem is London-centric. Endorsement bodies, tech hubs, and the majority of IFV applicants are London-based.
- **Regional clusters** — Yorkshire (Leeds/Sheffield/Bradford), West Midlands (Birmingham), and North West (Manchester/Liverpool) each have ~8-9% representation. These are secondary markets with growing immigration practices.
- **National firms** — 4 firms operate nationally (multi-office or remote). These are strategic because they can refer clients regardless of location.
- **Scotland/Wales** — Small representation (8 combined). IFV is UK-wide but these regions see fewer applications. Lower priority for initial outreach.

### 3.3 Market Penetration Strategy

| Phase | Target Regions | Rationale |
|-------|---------------|-----------|
| **Phase 1** (Weeks 1-2) | London, National | Highest density, IFV ecosystem epicenter |
| **Phase 2** (Weeks 3-4) | Yorkshire, West Midlands, North West | Secondary markets, growing IFV activity |
| **Phase 3** (Month 2+) | All remaining | Expand as IAA/Law Society data adds volume |

---

## 4. Engagement Recommendations by Tier

### 4.1 Tier 1 — Personal Outreach (10 firms)

**Profile:** Hand-verified IFV specialists with named key contacts. These firms are already advising Innovator Founder Visa applicants.

**Strategy:** High-touch, personal outreach across all channels simultaneously.

| Channel | Approach | Timing |
|---------|----------|--------|
| **Email** | Personal email from Jason. Reference their IFV work specifically. Include 1-sentence TorlyAI value prop + Calendly link. | Day 1 |
| **Phone** | Follow-up call 2-3 days after email. Script: introduce TorlyAI, offer a 15-minute demo. | Day 3-4 |
| **LinkedIn** | Connect request with personalized note mentioning their IFV specialization. | Day 1-2 |
| **Follow-up** | If no response after 7 days, send a shorter follow-up email with a case study or testimonial. | Day 7 |

**Target outcomes:**
- Demo booked within 2 weeks: 3-4 of 10 (30-40%)
- Qualified interest: 5-6 of 10 (50-60%)
- Expected conversions (pilot/paid): 1-2 of 10 (10-20%)

**Personalization checklist for each Tier 1 firm:**
- [ ] Research their recent IFV case work (website, LinkedIn posts)
- [ ] Identify the key contact's LinkedIn profile
- [ ] Draft a personalized email opening (not template)
- [ ] Prepare a firm-specific demo angle (e.g., "I saw you specialize in tech startups applying for IFV...")

### 4.2 Tier 2 — Semi-Personal Outreach (14 firms)

**Profile:** Known immigration firms with IFV relevance but less verified than Tier 1. Good email coverage (93%), some phone gaps.

**Strategy:** Templated email with a personalized first line. LinkedIn connect. Phone follow-up only for responders.

| Channel | Approach | Timing |
|---------|----------|--------|
| **Email** | Semi-personalized template. Personalized opener referencing their city/practice area. Standard body + CTA. | Day 1 |
| **LinkedIn** | Connect request with short note (same for all Tier 2). | Day 1-2 |
| **Phone** | Call only firms that open/click the email but don't respond. | Day 5-7 |
| **Follow-up email** | Shorter version for non-responders. | Day 7 |

**Target outcomes:**
- Email open rate: 40-50%
- Response rate: 15-20% (2-3 firms)
- Demo booked: 1-2 of 14
- Tier upgrade to Tier 1: 2-3 firms (based on response quality)

### 4.3 Tier 3 — Automated Sequence (85 firms)

**Profile:** SRA-registered immigration solicitors. Many may not handle IFV. Variable contact completeness (58% have email).

**Strategy:** Automated 4-email sequence over 14 days. LinkedIn connect for those with URLs. Phone only for hot leads (those who respond or click multiple times).

| Channel | Approach | Timing |
|---------|----------|--------|
| **Email (sequence)** | 4-email cold outreach sequence (see Section 5.1) | Days 1, 4, 8, 14 |
| **LinkedIn** | Connect request with generic note for the 45 firms with LinkedIn URLs. | Day 1-3 |
| **Phone** | Only for firms that reply or click 2+ emails. | Week 3+ |

**Email sequence targeting:**
- 49 firms with email addresses → send sequence
- 36 firms without email → skip email, LinkedIn-only outreach + website contact form

**Target outcomes:**
- Email deliverability: 90%+ (using verified domains)
- Open rate: 25-35%
- Reply rate: 3-5% (2-4 firms)
- Hidden Tier 2 identification: 3-5 firms upgraded based on response quality
- Demo booked: 0-1 from Tier 3 directly

---

## 5. Channel Strategy

### 5.1 Email — Primary Channel

**For Tier 1:** Fully personalized, one-to-one emails. No template.

**For Tier 2:** Semi-personalized template:
```
Subject: Quick question about your IFV client workflow, {firm_name}

Hi {contact_name/team},

I noticed {firm_name} handles Innovator Founder Visa applications
from your {city} office — I'm building a tool that helps immigration
advisers and their clients create investor-ready business plans.

Would you have 15 minutes this week for a quick demo?

Best,
Jason Xu
Founder, TorlyAI
```

**For Tier 3:** 4-email cold sequence:
- **Email 1 (Day 1):** Introduction — what TorlyAI does, how it helps IFV applicants
- **Email 2 (Day 4):** Value prop — specific pain point (business plan quality, time savings)
- **Email 3 (Day 8):** Social proof — case study or testimonial (when available)
- **Email 4 (Day 14):** Final touch — breakup email with option to unsubscribe

### 5.2 Phone — Tier 1 Primary, Others on Demand

| Scenario | Script Approach |
|----------|----------------|
| **Tier 1 cold call** | "Hi, I'm Jason from TorlyAI. We're building an AI tool that helps immigration advisers create professional business plans for IFV applications. I saw your firm specializes in this area — would you have 15 minutes for a quick demo?" |
| **Tier 2 warm call** (after email open) | "Hi, I'm Jason from TorlyAI. I sent an email a few days ago about our business plan tool for IFV advisers — wanted to follow up and see if you had any questions." |
| **Tier 3 hot lead** (after email reply/click) | Similar to Tier 2 warm call |

**Call schedule:**
- Week 1: Tier 1 firms (10 calls over 2-3 days)
- Week 2: Tier 2 email responders (estimated 2-3 calls)
- Week 3+: Tier 3 hot leads as they emerge

### 5.3 LinkedIn — Supplementary Channel

| Action | Target | Volume |
|--------|--------|--------|
| Connect request (personalized note) | Tier 1 key contacts | 10 |
| Connect request (standard note) | Tier 2 firms with LinkedIn | 9 |
| Connect request (generic note) | Tier 3 firms with LinkedIn | 45 |
| **Total connects** | | **64** |
| InMail follow-up | Tier 1 non-responders (after 7 days) | Up to 10 |

**LinkedIn daily limits:** Stay under 20 connection requests/day to avoid restrictions. Spread over 4-5 days.

---

## 6. Recommended Sequencing

### Week-by-Week Plan

| Week | Actions | Expected Outcomes |
|------|---------|-------------------|
| **Week 1** | Tier 1: send personalized emails (10), LinkedIn connects (10), begin phone calls (10) | 5-6 email opens, 2-3 LinkedIn accepts, 1-2 phone conversations |
| **Week 2** | Tier 1: phone follow-ups. Tier 2: send semi-personalized emails (14), LinkedIn connects (9) | Tier 1: 1-2 demos booked. Tier 2: 6-7 email opens, 1-2 replies |
| **Week 3** | Tier 3: launch automated email sequence for 49 firms with email. LinkedIn connects (45, over 3 days). Tier 1/2 follow-ups. | Tier 3 Email 1 sent. Tier 1: 1-2 more demos. |
| **Week 4** | All tiers: follow up non-responders. Tier 3: Emails 2-3 of sequence. Promote warm Tier 3 responders to Tier 2. Review overall metrics. | First Tier 3 replies. Campaign health assessment. |

### Daily Capacity Planning

| Activity | Daily Volume | Time per Item | Daily Time |
|----------|-------------|---------------|------------|
| Personalized emails (Tier 1/2) | 3-5 | 15 min | 45-75 min |
| Phone calls | 3-5 | 10 min | 30-50 min |
| LinkedIn connects | 10-15 | 2 min | 20-30 min |
| Email follow-ups | 5-10 | 5 min | 25-50 min |
| **Total daily outreach time** | | | **2-3.5 hours** |

---

## 7. Success Metrics & Targets

### 7.1 Campaign-Level KPIs

| Metric | Target | Measurement |
|--------|--------|-------------|
| **Firms contacted** (any channel) | 73/109 (67%) by end of Week 4 | `outreach_status != 'not_contacted'` |
| **Email open rate** | 35%+ (Tier 1/2), 25%+ (Tier 3) | Tracked in `outreach_log` |
| **Email reply rate** | 20%+ (Tier 1), 10%+ (Tier 2), 3%+ (Tier 3) | Tracked in `outreach_log` |
| **Calls made** | 25+ over 4 weeks | `outreach_log WHERE type='call'` |
| **LinkedIn connects sent** | 64 (all firms with URLs) | `outreach_log WHERE type='linkedin'` |
| **Demos booked** | 5-8 total | `outreach_status = 'demo_booked'` |
| **Pilots started** | 2-3 | `outreach_status = 'pilot_active'` |
| **Conversions** | 1-2 paying customers | `outreach_status = 'converted'` |

### 7.2 Per-Tier Targets

| Tier | Contacted | Responded | Demo | Pilot | Converted |
|------|-----------|-----------|------|-------|-----------|
| **Tier 1** (10) | 10 (100%) | 5 (50%) | 3 (30%) | 2 (20%) | 1 (10%) |
| **Tier 2** (14) | 14 (100%) | 3 (21%) | 2 (14%) | 1 (7%) | 0-1 |
| **Tier 3** (85) | 49 (58%)* | 3 (6%)* | 1 (2%)* | 0-1 | 0 |

*Tier 3 percentages are of the 49 firms with email addresses.

### 7.3 Tracking

All outreach activity should be logged in the `outreach_log` table and firm status updated via the web UI at `/prospects`:

```
not_contacted → email_sent → responded → demo_booked → pilot_active → converted
                                └─────→ declined
```

### 7.4 Review Cadence

| Checkpoint | When | Decision |
|-----------|------|----------|
| **Daily check** | Each morning | Review responses, update statuses, plan calls |
| **Week 1 review** | End of Week 1 | Assess Tier 1 response rate. Adjust messaging if <30% open rate. |
| **Week 2 review** | End of Week 2 | Decide Tier 3 sequence messaging based on Tier 2 results. |
| **Week 4 retrospective** | End of Week 4 | Full campaign analysis. Identify what worked. Plan next batch. |
| **Month 2 decision** | After IAA/Law Society data | Scale successful patterns to 1,000+ firms or pivot. |
