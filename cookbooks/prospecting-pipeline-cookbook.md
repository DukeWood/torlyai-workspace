# Prospecting Pipeline: Scrapers, Database & Web UI

**Version:** 1.0.0
**Last Updated:** March 2026
**Status:** Complete (109 firms scraped, LinkedIn enrichment done, web UI live)

This cookbook documents TorlyAI's end-to-end B2B prospecting system — from scraping UK immigration firm registries to managing outreach through a web dashboard. The system targets immigration solicitors, consultants, and advisers who could benefit from TorlyAI Desktop for their Innovator Founder Visa clients.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [Database Schema](#3-database-schema)
4. [Running the Scrapers](#4-running-the-scrapers)
5. [Web UI](#5-web-ui)
6. [Deduplication](#6-deduplication)
7. [Adding New Data Sources](#7-adding-new-data-sources)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. Overview

The prospecting pipeline solves a specific problem: finding UK immigration firms that advise Innovator Founder Visa applicants and tracking outreach to them.

**What it does:**

| Stage | Tool | Output |
|-------|------|--------|
| **Seed** | `seed-from-markdown.ts` | 42 hand-verified firms from research doc |
| **Scrape** | `scrape-sra.ts` | 67 SRA-registered immigration solicitors |
| **Scrape** | `scrape-iaa.ts` | IAA-regulated immigration advisers (pending — needs `--headful`) |
| **Scrape** | `scrape-lawsociety.ts` | Law Society FAS immigration solicitors (pending — needs `--headful`) |
| **Enrich** | `enrich-linkedin.ts` | LinkedIn company URLs for 61/109 firms (56%) |
| **Manage** | Web UI at `/prospects` | Filter, search, update outreach status |

**Current state:** 109 firms in database (10 Tier 1, 14 Tier 2, 85 Tier 3). IAA and Law Society scrapers are written but blocked by Cloudflare/Salesforce JS challenges — they'll add ~2,000 more firms when run in `--headful` mode.

---

## 2. Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Scraper Scripts (Bun CLI)                                    │
│                                                               │
│  seed-from-markdown.ts ──┐                                    │
│  scrape-sra.ts ──────────┤                                    │
│  scrape-iaa.ts ──────────┼──► SQLite (bun:sqlite)             │
│  scrape-lawsociety.ts ───┤    ~/.torlyai/prospects/prospects.db│
│  enrich-linkedin.ts ─────┘                                    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  Web Server (Fastify @ localhost:3847)                         │
│                                                               │
│  GET  /prospects          → HTML table with filters            │
│  GET  /prospects/api      → JSON API for client-side queries   │
│  PATCH /prospects/api/:id → Update status/notes inline         │
│                                                               │
│  Template: prospects.ejs (Eta engine)                          │
│  Route:    packages/web-server/src/routes/prospects.ts         │
└─────────────────────────────────────────────────────────────┘
```

**Key design decisions:**

- **bun:sqlite** — Zero external dependencies. The scraper scripts and web server both use Bun's built-in SQLite binding. When running inside Electron (Node.js runtime), the web route falls back gracefully.
- **Singleton DB** — `db.ts` exports a `getDb()` function that lazily opens the database and creates the schema on first call. All scrapers share this.
- **Rate limiting** — `utils/rate-limiter.ts` provides a configurable rate-limited `fetch()` wrapper. SRA uses 1 req/sec; LinkedIn uses 1 req/3 sec.

**File locations:**

| File | Purpose |
|------|---------|
| `scripts/scrape-prospects/db.ts` | Schema, types, CRUD helpers |
| `scripts/scrape-prospects/utils/rate-limiter.ts` | Rate-limited fetch wrapper |
| `scripts/scrape-prospects/utils/dedup.ts` | Firm name normalization & fuzzy matching |
| `scripts/scrape-prospects/seed-from-markdown.ts` | Import 42 manual firms |
| `scripts/scrape-prospects/scrape-sra.ts` | SRA Register scraper |
| `scripts/scrape-prospects/scrape-iaa.ts` | IAA Adviser Finder scraper (Playwright) |
| `scripts/scrape-prospects/scrape-lawsociety.ts` | Law Society FAS scraper |
| `scripts/scrape-prospects/enrich-linkedin.ts` | LinkedIn URL enrichment |
| `packages/web-server/src/routes/prospects.ts` | Web route (Fastify) |
| `packages/web-server/templates/prospects.ejs` | HTML template (Eta engine) |

---

## 3. Database Schema

Database location: `~/.torlyai/prospects/prospects.db`

### `firms` table

The primary table storing all prospected firms.

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER PK | Auto-increment |
| `name` | TEXT NOT NULL | Firm name |
| `type` | TEXT NOT NULL | `solicitor`, `consultant`, `accountant`, `barrister`, `other` |
| `registration_number` | TEXT | SRA number, IAA reference, etc. |
| `regulator` | TEXT | `sra`, `iaa`, `icaew`, `none`, NULL |
| `phone` | TEXT | Main phone number |
| `email` | TEXT | Main email address |
| `website` | TEXT | Firm website URL |
| `address` | TEXT | Full postal address |
| `city` | TEXT | City (extracted from address) |
| `region` | TEXT | UK region (inferred from city) |
| `tier` | INTEGER NOT NULL | 1 (high priority), 2 (medium), 3 (outreach pool) |
| `ifv_relevance` | INTEGER | 0–100 score of IFV relevance |
| `firm_size` | TEXT | `solo`, `small`, `medium`, `large`, NULL |
| `linkedin_url` | TEXT | LinkedIn company page URL |
| `outreach_status` | TEXT NOT NULL | Pipeline stage (see below) |
| `last_contact_date` | TEXT | ISO date of last contact |
| `notes` | TEXT | Free-text notes |
| `source` | TEXT NOT NULL | `manual`, `iaa`, `sra`, `lawsociety`, `linkedin`, `web` |
| `source_url` | TEXT | URL of original listing |
| `scraped_at` | TEXT | ISO timestamp when scraped |
| `verified_at` | TEXT | ISO date when manually verified |
| `created_at` | TEXT | Auto-set on insert |
| `updated_at` | TEXT | Auto-updated on changes |

**Uniqueness constraint:** `UNIQUE(name, city)` — prevents duplicate firms in the same city.

**Outreach status progression:**
```
not_contacted → email_sent → responded → demo_booked → pilot_active → converted
                                └─────→ declined
```

### `contacts` table

Individual contacts at each firm (linked via `firm_id`).

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER PK | Auto-increment |
| `firm_id` | INTEGER FK | References `firms(id)` ON DELETE CASCADE |
| `name` | TEXT NOT NULL | Contact name |
| `role` | TEXT | Job title / role |
| `email` | TEXT | Direct email |
| `phone` | TEXT | Direct phone |
| `linkedin_url` | TEXT | Personal LinkedIn URL |
| `is_primary` | INTEGER | 1 = primary contact, 0 = secondary |
| `notes` | TEXT | Free-text notes |
| `created_at` | TEXT | Auto-set on insert |

### `outreach_log` table

Tracks every interaction with a firm (emails, calls, LinkedIn messages, meetings).

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER PK | Auto-increment |
| `firm_id` | INTEGER FK | References `firms(id)` ON DELETE CASCADE |
| `contact_id` | INTEGER FK | References `contacts(id)` ON DELETE SET NULL |
| `type` | TEXT NOT NULL | `email`, `call`, `linkedin`, `meeting`, `demo`, `other` |
| `direction` | TEXT NOT NULL | `outbound` or `inbound` |
| `subject` | TEXT | Email subject line or call topic |
| `outcome` | TEXT | What happened (e.g., "voicemail left", "demo scheduled") |
| `occurred_at` | TEXT | ISO timestamp |

### Indexes

```sql
idx_firms_tier       ON firms(tier)
idx_firms_outreach   ON firms(outreach_status)
idx_firms_region     ON firms(region)
idx_contacts_firm    ON contacts(firm_id)
idx_outreach_firm    ON outreach_log(firm_id)
```

---

## 4. Running the Scrapers

All scrapers are standalone Bun scripts in `scripts/scrape-prospects/`. They share the same database module and create the schema on first run.

### 4.1 `seed-from-markdown.ts` — Import Hand-Verified Firms

Seeds the database from a markdown research document containing 42 firms across 3 tiers. This was the initial data source before automated scraping.

```bash
bun run scripts/scrape-prospects/seed-from-markdown.ts
```

**What it does:**
1. Reads `docs/Backlogs/b2b-immigration-agent-prospects.md`
2. Parses markdown tables for Tier 1 (10 firms), Tier 2 (14 firms), and Tier 3 (18 firms)
3. Extracts firm name, phone, email, location, contacts, and notes
4. Infers `type` (solicitor/consultant/barrister) from firm name
5. Infers `region` from city name
6. Inserts firms and associated contacts
7. Uses `INSERT OR IGNORE` to skip duplicates on re-run

**Output:** 42 firms + associated contacts.

### 4.2 `scrape-sra.ts` — SRA Register

Scrapes the Solicitors Regulation Authority register for immigration-tagged solicitor firms.

```bash
# Live run
bun run scripts/scrape-prospects/scrape-sra.ts

# Preview without writing to DB
bun run scripts/scrape-prospects/scrape-sra.ts --dry-run
```

**How it works:**
1. Searches SRA register HTML for "immigration" (organisation search)
2. Uses `X-Requested-With: XMLHttpRequest` header to get AJAX result pages
3. Paginates through results (offset 0 → 5 → 55 → 105)
4. For each firm, fetches the detail page to extract phone, email, website, and full address
5. Infers city from address (walks backwards, skips "England" and postcodes)
6. Rate-limited to 1 request/second via `utils/rate-limiter.ts`
7. Deduplicates against existing DB entries by `(name, city)`

**Output:** ~67 new firms (type: `solicitor`, regulator: `sra`, tier: 3, ifv_relevance: 60).

### 4.3 `scrape-iaa.ts` — IAA Adviser Finder (Playwright)

Scrapes the Immigration Advice Authority (formerly OISC) portal for regulated immigration advisers.

```bash
# Headless mode (may fail — Salesforce LWC requires real browser)
bun run scripts/scrape-prospects/scrape-iaa.ts

# Visible browser for debugging/manual intervention
bun run scripts/scrape-prospects/scrape-iaa.ts --headful

# Preview mode
bun run scripts/scrape-prospects/scrape-iaa.ts --dry-run
```

**Prerequisites:**
```bash
bun add -d playwright
bunx playwright install chromium
```

**How it works:**
1. Uses Playwright to launch Chromium and navigate to the Salesforce Experience Cloud portal
2. Searches 13 major UK cities with 50-mile radius
3. Fills the location input via `page.evaluate()` (Salesforce LWC inputs are nested in custom components)
4. Tries 3 extraction strategies: table rows, IAA reference pattern matching (`F` + 9+ digits), and result card parsing
5. Saves debug screenshots to `/tmp/iaa-*.png` on first search and errors

**Status:** ⚠️ Needs `--headful` — the Salesforce Aura/LWC portal requires CSRF tokens and session state that headless mode struggles with. Expected to yield ~1,000+ advisers once working.

**Output:** Type: `consultant`, regulator: `iaa`, tier: 3, ifv_relevance: 55.

### 4.4 `scrape-lawsociety.ts` — Law Society Find a Solicitor

Scrapes the Law Society's Find a Solicitor (FAS) directory for immigration solicitors.

```bash
# HTTP mode (may hit Cloudflare 403)
bun run scripts/scrape-prospects/scrape-lawsociety.ts

# Playwright fallback
bun run scripts/scrape-prospects/scrape-lawsociety.ts --headful

# Preview mode
bun run scripts/scrape-prospects/scrape-lawsociety.ts --dry-run
```

**How it works:**
1. Constructs search URLs with `UmbrellaLegalIssue=LIUIMM` (immigration category code)
2. Searches 12 major UK cities via GET requests with pagination
3. Parses `<section class="solicitor-outer">` blocks for firm name, address, phone, email, website
4. Uses both DB-level (`getFirmByNameCity`) and fuzzy (`isDuplicate`) dedup to avoid overlap with SRA data
5. Falls back to Playwright if blocked by Cloudflare (403/503)

**Status:** ⚠️ Needs `--headful` — Cloudflare JS challenge blocks direct HTTP requests. Expected to yield ~1,000+ solicitors once working.

**Output:** Type: `solicitor`, regulator: `sra` (Law Society lists SRA-regulated firms), source: `lawsociety`.

### 4.5 `enrich-linkedin.ts` — LinkedIn URL Enrichment

Adds LinkedIn company page URLs to firms that don't have one.

```bash
# Live enrichment
bun run scripts/scrape-prospects/enrich-linkedin.ts

# Preview candidate URLs
bun run scripts/scrape-prospects/enrich-linkedin.ts --dry-run
```

**How it works:**
1. Queries all firms with `linkedin_url IS NULL`
2. Generates candidate LinkedIn URLs by slugifying the firm name (e.g., "Cranbrook Legal" → `linkedin.com/company/cranbrook-legal`)
3. Tries multiple variations: base slug, without common suffixes (`-solicitors`, `-llp`), with added suffixes
4. Sends HEAD requests to LinkedIn with `redirect: "manual"` — 200 means the page exists, 302/303 means redirect to login (page doesn't exist)
5. Rate-limited to 1 request per 3 seconds (conservative for LinkedIn)
6. Updates the firm's `linkedin_url` field on match

**Output:** Updated `linkedin_url` for matched firms. Current hit rate: 61/109 (56%).

> **Note:** Results are best-effort. Manual verification is recommended for Tier 1 and Tier 2 firms.

---

## 5. Web UI

The prospects web UI is served by the TorlyAI web server (Fastify) at `localhost:3847/prospects`.

### Routes

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/prospects` | HTML page with filterable firm table |
| GET | `/prospects/api` | JSON API for client-side filtering |
| PATCH | `/prospects/api/:id` | Update firm status or notes inline |

### Filters

The HTML page and JSON API both support these query parameters:

| Parameter | Example | Description |
|-----------|---------|-------------|
| `tier` | `?tier=1` | Filter by tier (1, 2, or 3) |
| `status` | `?status=email_sent` | Filter by outreach status |
| `region` | `?region=London` | Filter by region (fuzzy match on region and city) |
| `q` | `?q=cranbrook` | Free-text search across name, email, and notes |

### Inline Status Editing

The PATCH endpoint at `/prospects/api/:id` allows updating a firm's outreach status or notes directly from the table:

```bash
# Example: mark firm #42 as email_sent
curl -X PATCH localhost:3847/prospects/api/42 \
  -H "Content-Type: application/json" \
  -d '{"outreach_status": "email_sent"}'
```

When `outreach_status` changes from `not_contacted`, the `last_contact_date` is automatically set to the current timestamp.

### Stats Summary

The page header shows aggregate stats from `getStats()`:
- Total firms count
- Breakdown by tier (Tier 1 / Tier 2 / Tier 3)
- Breakdown by outreach status

### Electron Compatibility

The route includes a fallback for when `bun:sqlite` is unavailable (i.e., running inside Electron's Node.js process). In this case, the page renders with `hasData: false` showing an empty state.

---

## 6. Deduplication

Deduplication operates at two levels:

### Level 1: Database Constraint

The `UNIQUE(name, city)` constraint on the `firms` table prevents exact duplicates. All scrapers use `INSERT OR IGNORE` which silently skips constraint violations.

### Level 2: Fuzzy Matching (`utils/dedup.ts`)

The `isDuplicate()` function handles cases where the same firm appears with slightly different names across sources (e.g., "Cranbrook Legal Solicitors" from SRA vs "Cranbrook Legal" from Law Society).

**Normalization rules (`normalizeFirmName`):**
1. Lowercase the name
2. Strip apostrophes and punctuation
3. Remove leading "The"
4. Strip common suffixes: `solicitors`, `llp`, `ltd`, `limited`, `law`, `legal`, `barristers`, `chambers`, `consultants`, `advisors`, `associates`, `partnership`, `group`, etc.

**Match logic:**
- If normalized names match AND either city is unknown → duplicate
- If normalized names match AND cities match (case-insensitive) → duplicate
- Otherwise → not a duplicate

The Law Society scraper (`scrape-lawsociety.ts`) uses this fuzzy matcher against all existing DB firms before inserting, since its results heavily overlap with SRA data.

---

## 7. Adding New Data Sources

To write a new scraper:

### Step 1: Create the Script

Create `scripts/scrape-prospects/scrape-<source>.ts`:

```typescript
#!/usr/bin/env bun
import { insertFirm, getFirmByNameCity, getDb } from "./db";
import { createRateLimiter } from "./utils/rate-limiter";
import type { FirmInsert } from "./db";

const DRY_RUN = process.argv.includes("--dry-run");
const RATE_LIMIT = createRateLimiter(1); // adjust per-source

async function main(): Promise<void> {
  console.log("=== My Source Scraper ===");
  if (DRY_RUN) console.log("[DRY RUN]\n");
  if (!DRY_RUN) getDb(); // ensure schema

  // 1. Fetch search results (HTML parsing / API calls)
  // 2. For each result, construct a FirmInsert
  // 3. Check for duplicates: getFirmByNameCity(name, city)
  // 4. Insert: insertFirm(firm)

  console.log("\n--- Summary ---");
}

main();
```

### Step 2: Follow Conventions

- Support `--dry-run` flag (preview without DB writes)
- Support `--headful` flag if using Playwright
- Use `createRateLimiter()` — be respectful of target sites
- Set appropriate `source` field (add to the CHECK constraint in `db.ts` if needed)
- Set `tier: 3` for newly scraped firms (promote manually after verification)
- Log progress with `[N/total]` format
- Print a summary at the end

### Step 3: Handle Deduplication

For sources that may overlap with existing data (SRA, Law Society):
```typescript
import { isDuplicate } from "./utils/dedup";
import { getAllFirms } from "./db";

const allFirms = getAllFirms();
const isDup = allFirms.some(existing =>
  isDuplicate(newName, newCity, existing.name, existing.city ?? null)
);
```

### Step 4: Run and Verify

```bash
# Preview first
bun run scripts/scrape-prospects/scrape-<source>.ts --dry-run

# Then live run
bun run scripts/scrape-prospects/scrape-<source>.ts
```

---

## 8. Troubleshooting

### 403/503 Errors (Cloudflare / reCAPTCHA)

**Symptom:** Scraper reports `BLOCKED by reCAPTCHA (403)` or receives 503.

**Cause:** Sites like Law Society FAS and IAA use Cloudflare JS challenges or Salesforce session state that block direct HTTP requests.

**Fix:** Run with `--headful` to use Playwright with a visible browser:
```bash
bun run scripts/scrape-prospects/scrape-lawsociety.ts --headful
```
You may need to manually solve a CAPTCHA in the visible browser window on the first request.

### `bun:sqlite` Not Available

**Symptom:** Error importing `bun:sqlite` or `Database is not a constructor`.

**Cause:** Running inside Node.js or Electron instead of Bun.

**Fix:** Scraper scripts must be run with Bun:
```bash
bun run scripts/scrape-prospects/scrape-sra.ts  # ✅
node scripts/scrape-prospects/scrape-sra.ts     # ❌
```

The web server route handles this gracefully — it catches the import error and falls back to an empty state.

### Duplicate Firms After Re-Run

**Symptom:** Same firms appear multiple times in the database.

**Cause:** The `UNIQUE(name, city)` constraint only prevents exact matches. Slight name variations across sources bypass it.

**Fix:** The fuzzy dedup in `utils/dedup.ts` handles this for scrapers that use it (Law Society). For manual cleanup:
```sql
-- Find potential duplicates
SELECT f1.id, f1.name, f1.city, f2.id, f2.name, f2.city
FROM firms f1
JOIN firms f2 ON f1.id < f2.id
  AND LOWER(REPLACE(f1.name, ' Solicitors', '')) = LOWER(REPLACE(f2.name, ' Solicitors', ''))
  AND (f1.city = f2.city OR f1.city IS NULL OR f2.city IS NULL);
```

### Playwright Not Installed

**Symptom:** `ERROR: Playwright is not installed.`

**Fix:**
```bash
bun add -d playwright
bunx playwright install chromium
```

### LinkedIn Enrichment Low Hit Rate

**Symptom:** Most firms show `NOT FOUND` during LinkedIn enrichment.

**Cause:** LinkedIn company page slugs don't always match the firm name exactly. Some firms may not have a LinkedIn presence.

**Fix:**
- For Tier 1/2 firms, manually search LinkedIn and update the `linkedin_url` via the web UI or SQL
- The enrichment script tries multiple slug variations but can't cover all cases
- Consider using a paid LinkedIn API or manual lookup for high-priority firms

### Database Location

The database lives at `~/.torlyai/prospects/prospects.db`. To inspect it directly:
```bash
# Using Bun
bun -e "const {Database} = require('bun:sqlite'); const db = new Database('$HOME/.torlyai/prospects/prospects.db'); console.log(db.prepare('SELECT COUNT(*) as count FROM firms').get())"

# Using sqlite3 CLI (if installed)
sqlite3 ~/.torlyai/prospects/prospects.db "SELECT tier, COUNT(*) FROM firms GROUP BY tier;"
```
