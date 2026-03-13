# TorlyAI 4-Week Growth Strategy: 30 Premium + 10 Autopilot Users

## Context

TorlyAI is a live AI platform helping entrepreneurs apply for the UK Innovator Founder Visa. It replaces £5,000-15,000 consultants with 6 specialized AI agents at £168/week (Premium) or £1,998/quarter (Autopilot done-for-you).

**Goal:** 30 new Premium subscribers + 10 new Autopilot customers in 4 weeks.

### AS-IS (Real Data — March 10, 2026)

| Metric | Actual |
|--------|--------|
| Registered users | **29 real** (+ 4 seed accounts) |
| Premium subscribers | **2 active** (both may have expired Mar 6) |
| Autopilot subscribers | **3 real** (+ 2 founder accounts) |
| Newsletter subscribers | **1** (the founder) |
| Anonymous assessment sessions | **46** (0 converted to accounts) |
| Total assessments completed | **41** |
| Desktop licenses active | **4** |
| Blog content | **49 pages** of SEO content (organic traffic, low conversion) |
| Assessment-to-signup conversion | **0%** (funnel is broken) |

### TO-BE (4 Weeks Out)

| Metric | Target |
|--------|--------|
| Premium subscribers | **30 new** |
| Autopilot customers | **10 new** |
| Registered users | **200+** (needed to feed Premium pipeline) |
| Assessment-to-signup conversion | **15-25%** |
| Blog-to-assessment conversion | **5-10%** |
| Newsletter subscribers | **100+** |

### Critical Gap Analysis

The original plan assumed 2,500 activatable users. Reality: **29 users, 0% conversion rate, broken signup funnel.** The strategy must address three problems in order:

1. **Fix the leaking bucket** — Assessment funnel converts 0/46 anonymous users to accounts
2. **Drive new traffic** — Only 29 registered users means acquisition is the primary challenge
3. **Convert to paid** — B2B (immigration agents) + B2C (direct applicants) dual approach

---

## Two-Track Strategy

### Track A: Product Fixes (Week 0-1) — Fix the Leaking Bucket
### Track B: Marketing & Sales (Weeks 1-4) — Fill the Bucket

Both tracks run in parallel. Track A is prerequisite infrastructure; without it, all marketing spend leaks out.

---

## Track A: Product Funnel Fixes (Week 0-1)

### Problem: 46 assessments, 0 signups

The assessment flow gives users full results without requiring registration. Signup prompts are optional (user must click "Download Report") and the hard gate only appears after exhausting all 5 credits. Migration code exists but is never triggered.

### Fix 1: Auto-show signup prompt after 1st assessment completion
**File:** `/components/assessment/AnonymousAssessmentWizard.tsx` (line ~162)
- Change from click-triggered to auto-triggered after results load
- Show "Save Your Results — Create Free Account" modal automatically
- Include value props: "Access results anytime", "Track multiple ideas", "Get personalized recommendations"
- Allow dismissal but track in analytics

### Fix 2: Soft gate after 2nd assessment
**File:** `/components/assessment/AssessmentResultDisplay.tsx`
- After 2nd anonymous assessment, blur the bottom half of results
- Show: "Create a free account to see your full analysis and compare ideas"
- Still allow dismissal, but add friction

### Fix 3: Replace Desktop CTA with signup CTA on results page
**File:** `/components/assessment/AssessmentResultDisplay.tsx` (lines 625-670)
- Current: Promotes Desktop app (Premium) to anonymous users who haven't even signed up
- Change to: "Save & Track Your Results" → free account signup
- Move Desktop/Premium CTA to authenticated user experience

### Fix 4: Add blog-to-assessment CTAs
- Every blog post should end with: "Check your Innovator Visa readiness in 5 minutes — Free AI Assessment"
- Add inline CTA after first 2 paragraphs of each post
- Add sticky banner on blog pages

### Fix 5: Newsletter capture on blog
- Add email capture popup on blog (exit-intent or scroll-triggered)
- Offer: "Get our weekly UK visa update + free assessment"

### Fix 6: Security fix
- Sanitize user with XSS payload in `full_name` field (user `snmkhn.996+1@gmail.com`)
- Add input validation on full_name field

### Key Files to Modify

| File | Change |
|------|--------|
| `components/assessment/AnonymousAssessmentWizard.tsx` | Auto-trigger signup prompt after 1st assessment |
| `components/assessment/AssessmentResultDisplay.tsx` | Replace Desktop CTA with signup CTA; add soft gate after 2nd assessment |
| `components/assessment/DownloadReportPrompt.tsx` | Make auto-showing, not click-dependent |
| Blog WordPress theme | Add assessment CTAs inline + sticky banner |
| Blog WordPress | Add newsletter popup |

---

## Track B: Marketing & Sales Strategy (Weeks 1-4)

### Channel Strategy (ORB Framework)

**Owned:** Blog (49 pages SEO content), email list (build from 1 to 100+), Discord, in-app
**Rented:** Reddit, LinkedIn, Google Ads, YouTube
**Borrowed:** Amazon book, podcast appearances, immigration agent partnerships (B2B)

### The B2B Angle: Immigration Agents as a Multiplier

This is the highest-leverage channel. Immigration agents/consultants handle dozens of IFV applicants. One agent partnership = many Premium/Autopilot referrals.

**Why agents would partner with TorlyAI:**
- They charge £5,000-15,000 per client but spend 40-60 hours per application
- TorlyAI can handle the business plan + financial modeling work, freeing agents for high-value advisory
- White-label or referral arrangement: agent charges client, uses TorlyAI as backend tool
- Agent gets better outcomes for clients (faster, AI-augmented) while maintaining their fee

---

## Week 1: Fix Funnel + Launch B2B Outreach

**Targets: 3 Premium, 1 Autopilot**

### Product (Track A)
- Deploy funnel fixes (Fix 1-5 above)
- Verify assessment → signup → migration flow works end-to-end
- Add analytics tracking for each funnel stage

### B2B: Immigration Agent Outreach
- **Research**: Build list of 50 UK immigration consultants/agents who handle IFV applications
  - Sources: OISC register, LinkedIn search "immigration consultant innovator visa", Google
  - Focus on solo practitioners and small firms (faster decision-making)
- **Outreach template**: Cold email introducing TorlyAI as a tool that complements their practice
  - Subject: "AI tool for your Innovator Visa clients' business plans"
  - Angle: "Your clients need business plans. You need to focus on immigration law. We handle the business plan generation so you can focus on the legal work."
  - Offer: Free Autopilot demo for their next client
- **Send 10 personalized emails** this week
- **LinkedIn connect** with 20 immigration consultants

### B2C: Content + Community
- **Reddit**: Begin posting helpful answers in r/ukvisa (2/day, no links, build credibility)
- **LinkedIn**: Founder posts 2x this week — "Why 90% of IFV applications stall" + case study
- **Blog**: Publish 1 new high-value post: "How Immigration Agents Can Use AI to 10x Their IFV Practice" (serves B2B SEO + outreach content)

### Email
- Set up email infrastructure (Resend/Mailchimp)
- Create welcome sequence for new signups (3 emails: welcome → assessment results breakdown → Premium intro)

---

## Week 2: Scale Outreach + First Conversions

**Targets: 7 Premium, 2 Autopilot (cumulative: 10 Premium, 3 Autopilot)**

### B2B: Immigration Agents
- **Follow up** on Week 1 emails (1st follow-up, 3 days after initial)
- **Send 15 more outreach emails** (total: 25 agents contacted)
- **Book 3-5 demo calls** with interested agents
- **Demo call script**:
  1. Show their client's journey: assessment → business plan → financial model → endorsement
  2. Demonstrate Autopilot: "Your client gets a complete submission package. You review and submit."
  3. Pricing for agents: bulk Autopilot packages or referral commission (20% of £1,998 = ~£400/referral)
- **Close 1-2 agent partnerships** this week

### B2C: Paid + Organic
- **Google Ads** (£50/day): Target "innovator founder visa business plan", "UK startup visa help"
  - Landing page: free assessment (now with working conversion funnel)
  - Expected: 20-30 clicks/day → 10-15 assessments → 2-3 signups → 1 Premium
- **LinkedIn Ads** (£20/day): Target entrepreneurs + UK visa interest
  - Ad: "Check your Innovator Visa readiness in 5 minutes — Free AI Assessment"
- **Blog SEO**: Optimize top 5 highest-traffic posts with assessment CTAs
- **Reddit**: Post value-first long-form content: "Complete guide to IFV business plan requirements"

### Email Nurture
- Send first nurture sequence to new signups from Week 1
- A/B test: immediate Premium pitch vs. education-first approach

---

## Week 3: Accelerate B2B + Launch Referral Program

**Targets: 10 Premium, 4 Autopilot (cumulative: 20 Premium, 7 Autopilot)**

### B2B: Immigration Agents (Primary Revenue Driver)
- **Send 15 more outreach emails** (total: 40 agents contacted)
- **Follow up** all previous contacts
- **Close 2-3 more agent partnerships**
- **Agent onboarding**: Give partnered agents:
  - Dedicated referral link with tracking
  - Co-branded assessment page (optional): "Recommended by [Agent Name]"
  - Autopilot discount: £1,498 (agent-exclusive pricing, agent keeps margin)
- **Ask satisfied agent partners for introductions** to other agents

### B2C: Referral + Community
- **Launch referral program**: "Refer a friend → both get 1 free week of Premium"
- **Discord**: Run live "Office Hours" — answer IFV questions for 45 min, demo the tool
- **LinkedIn**: Publish agent success story (if permitted): "How [Agent] used AI to process 3 IFV applications in 1 week"
- **YouTube**: Record "UK Innovator Visa: Business Plan Walkthrough with AI" (screen recording of TorlyAI in action)

### Paid Ads
- Google Ads: Increase to £70/day, add remarketing for assessment completers who didn't sign up
- LinkedIn Ads: Continue at £20/day, test "Immigration Agent" targeting

### Autopilot Upsell
- Email all Premium users (7+ days active): "You've made great progress. Here's what Autopilot delivers in the same timeframe."
- For low-activity Premium users: "Struggling to find time? Let our agents do the work."

---

## Week 4: Close + Compound

**Targets: 10 Premium, 3 Autopilot (cumulative: 30 Premium, 10 Autopilot)**

### B2B: Final Push
- **Send remaining outreach** (total: 50 agents contacted over 4 weeks)
- **Follow up all threads** — decision pressure: "We're limiting agent partnerships to 10 per quarter for quality control"
- **Webinar for agents**: "How AI is Changing Immigration Consulting — Live Demo" (invite all 50 contacted agents)
- **Close remaining Autopilot targets** through agent referrals

### B2C: Urgency + Scale
- **Email to all registered users**: "Endorsement body capacity is limited this quarter. Start your application now."
- **Blog**: Publish cost comparison piece: "UK Innovator Visa 2026: Consultants vs DIY vs AI (Real Cost Breakdown)"
- **Product Hunt**: Soft launch (not full campaign — save for later when numbers are stronger)
- **Reddit AMA**: "I built an AI tool for UK Innovator Visa applications. AMA." (by now have 3 weeks of credible comment history)

### Paid Ads
- Google Ads: Increase to £80/day for final push
- LinkedIn: Final burst targeting + retargeting
- Total ad spend Week 4: ~£700

### Referral Push
- Email all users: "Refer a friend this week — both get a bonus week free"
- Agent partners: Bonus £100 per referral this week only

---

## Revenue Model

### Where the 30 Premium + 10 Autopilot Come From

| Source | Premium | Autopilot | Reasoning |
|--------|---------|-----------|-----------|
| B2B agent referrals | 10 | 6 | 5 agent partnerships × 2 Premium + 1-2 Autopilot each |
| Google/LinkedIn Ads | 8 | 1 | £3,500 spend → ~700 clicks → ~70 assessments → ~15 signups → 8 Premium |
| Blog SEO (fixed funnel) | 5 | 0 | Existing traffic + working CTAs |
| Reddit/LinkedIn organic | 4 | 1 | High-intent community engagement |
| Referrals from users | 2 | 1 | Small numbers early, compounds later |
| Direct outreach/upsell | 1 | 1 | Premium→Autopilot conversion |
| **Total** | **30** | **10** | |

### Financial Summary

**4-Week Marketing Budget:**

| Item | Total |
|------|-------|
| Google Ads (£50-80/day) | ~£1,750 |
| LinkedIn Ads (£20/day) | ~£560 |
| Email platform (Resend/Mailchimp) | ~£50 |
| Referral program credits | ~£300 |
| Video production (1 YouTube video) | ~£100 |
| Agent webinar platform | ~£50 |
| **Total** | **~£2,810** |

**Expected Revenue at Target:**
- 30 Premium × £168/week × ~3 weeks avg = **£15,120**
- 10 Autopilot × £1,998 = **£19,980**
- **Total: ~£35,100** (12.5x ROI)

---

## Weekly Scorecard

| Metric | Wk 1 | Wk 2 | Wk 3 | Wk 4 |
|--------|-------|-------|-------|-------|
| Premium (cumulative) | 3 | 10 | 20 | 30 |
| Autopilot (cumulative) | 1 | 3 | 7 | 10 |
| New registered users | 20 | 50 | 70 | 60 |
| Agent outreach sent | 10 | 25 | 40 | 50 |
| Agent partnerships closed | 0 | 2 | 4 | 5 |
| Assessment-to-signup rate | 15% | 20% | 22% | 25% |
| Blog-to-assessment rate | 3% | 5% | 7% | 8% |
| Email list size | 20 | 70 | 140 | 200 |

---

## Risk Mitigation

| Risk | Mitigation |
|------|-----------|
| Agent outreach gets low response | Increase volume to 100 agents; try warm intros via LinkedIn before cold email |
| Funnel fixes take longer than Week 1 | Prioritize Fix 1 (auto-signup prompt) only — it's the highest-leverage single change |
| Google Ads CPC too high | Shift budget to LinkedIn; these are niche keywords with low competition |
| Premium churn before Autopilot upsell | Start Autopilot upsell email at Day 5, not Day 14 |
| Blog traffic lower than expected | Focus on Reddit/LinkedIn organic as primary B2C channels |
| Agent partnerships close slowly | Offer first client free Autopilot trial as proof of concept |

---

## Verification

### Track A (Product Fixes)
- Test: Complete anonymous assessment → verify auto-signup prompt appears
- Test: Create account after assessment → verify assessment migrates to user profile
- Test: Blog pages have assessment CTAs (manual check)
- Monitor: Assessment-to-signup conversion rate in analytics (target: 15%+ within Week 1)

### Track B (Marketing)
- Monitor: Stripe dashboard for new Premium/Autopilot subscriptions daily
- Track: Agent outreach pipeline in spreadsheet (contacted → responded → demo booked → closed)
- Review: Google/LinkedIn Ads performance daily, adjust targeting weekly
- Monitor: Email open/click rates (target: 35% open, 5% click)
- Weekly Friday review: compare scorecard actuals to targets, adjust Week+1 tactics
