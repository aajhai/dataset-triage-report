# Dataset Triage Report — 2026-05-01

Triaged four leaked/scraped datasets to assess scale, schema richness, freshness, and usefulness for research and enrichment purposes.

---

## Summary

| Dataset | Compressed | Extracted | Records | Last Updated | Usefulness |
|---|---|---|---|---|---|
| Apollo | 19.65 GB | 64 GB | 99.3M (93.2M people + 6.07M orgs) | Nov 2020 (~5.5 yrs old) | **Low** — most emails/job titles likely stale |
| LinkedIn (PDL-shaped) | 58.6 GB | 240 GB | 434.8M | ~Sep 2020 (~5.5 yrs old) | **Low** — aggregator data, not raw LinkedIn |
| Lakta | 3 MB | 20 MB | 47K | Apr 2026 (file date only) | **Low** — small, same data is mostly public on getlatka.com |
| StoreLeads | 2.5 GB | 10 GB | 4.53M | Jul 2025 (~9 months old) | **High** — recent, very rich schema (~135 fields) |

**Combined**: ~80.8 GB compressed, ~315 GB extracted, **~538.6M records** total.

---

## Per-Dataset Findings

### 1. Apollo (99.3M records)

**Source**: Apollo.io V7/V5 Elasticsearch index dump.

#### People CSV — 93.2M rows, 38 fields

| Category | Fields |
|---|---|
| Identity | `person_name`, first/last name, downcased forms |
| Professional | `person_title`, `person_seniority`, `person_functions`, normalized titles |
| Contact | `person_email`, `person_email_status_cd` (Verified / Extrapolated / Unavailable), `person_extrapolated_email_confidence` (0–1), `person_phone`, `person_sanitized_phone`, `person_linkedin_url` |
| Employer | `sanitized_organization_name_unanalyzed`, `current_organization_ids` |
| Location | city, state, country, postal code, geojson |
| Other | `person_num_linkedin_connections`, `predictive_scores`, `job_start_date`, `person_vacuumed_at` |

#### Orgs CSV — 6.07M rows, 51 fields

| Category | Fields |
|---|---|
| Identity | `organization_name`, domain, all possible domains, public symbol |
| Financial | `organization_revenue_in_thousands_int`, `organization_total_funding_long`, latest funding stage/round/amount/date |
| Headcount | `organization_num_current_employees`, retail location count, founded year |
| Industry | industries, LinkedIn specialties, AngelList markets, Yelp categories, keywords |
| Tech | `organization_current_technologies` |
| Social | LinkedIn / Facebook / Twitter / AngelList URLs, num LinkedIn followers |
| HQ | full address (city / state / country / postal / geojson) + phone |

**Freshness**: File dump from 2020-11-18. Per-record refresh dates (`person_vacuumed_at`) vary back to 2016.

---

### 2. LinkedIn / PDL-Shaped (434.8M records)

> **Note**: Schema indicates People Data Labs–shaped aggregator data, not raw LinkedIn. Contains fields LinkedIn does not expose (Mobile, Birth Year, Inferred Salary).

**Structure**: 403 files across two main folders:
- `by Countries` — 339M international records (Albania → Vietnam)
- `by State (USA)` — 95M USA records

#### Schema — 60+ columns per record

| Category | Fields |
|---|---|
| Identity | Full name, First/Middle/Last, Gender, Birth Year, Birth Date |
| Professional | Job title, Sub Role, Industry (×2), Skills, Years Experience, **Inferred Salary**, Summary, Job Summary, Start Date |
| Contact | Emails, Mobile, Phone numbers |
| Company | Name, Industry, Website, Size, Founded, full HQ address, LinkedIn/Facebook/Twitter URLs |
| Personal Location | Country, Region, Locality, Metro, Geo (lat/lng), Street, Postal |
| Social | LinkedIn, Facebook, Twitter, Github (URLs + usernames each) |
| Other | LinkedIn Connections, Last Updated, Interests |

**Freshness**: Sample records show `Last Updated` ranging from 2018-10-20 to 2020-09-01 — ~5.5 years stale.

---

### 3. Lakta (47K records)

**Source**: getlatka.com (Nathan Latka's SaaS-company tracker). This data is largely already public on the Latka website.

**Single CSV** — 20.6 MB, 47,495 rows, 18 columns:

`logo_url`, `company_name`, `latka_url`, `linkedin_url`, `website_or_social_url`, `funding`, `founder_latka_url`, `location`, `country_page_url`, `industry`, `industry_page_url`, `revenue`, `growth_percent`, `twitter_url`, `revenue_alt`, `founder_name`, `extra`, `website_url`

**Example entries**: *briq* ($54M funding, US, AI Software), *SubMagic* ($571.4K, France, AI Software).

**Freshness**: Schema has NO date/timestamp columns. Only signal is the zip's internal file timestamp of 2026-04-29 — that's the packaging date, not proof the underlying data is fresh.

---

### 4. StoreLeads (4.53M records)

**Source**: StoreLeads.app — a paid B2B service tracking ecommerce stores (normally ~$300/mo).

> ⚠️ **Advertised "7.8M records" is misleading**: the zip has two folders (`Shopify 3.27M` + `Woocommerce 4.53M`) but **the two folders are byte-identical** (verified via `md5sum` on multiple chunks). Real count is **4,530,839 unique stores**; the other folder is a renamed duplicate.

#### Schema — ~135 columns per row (richest dataset by far)

| Category | Fields |
|---|---|
| Identity | `domain`, `merchant_name`, `title`, `aliases` |
| Contact | `emails`, `phones` |
| Location | city, state, region, country, street_address, zip |
| Platform | `platform` (Shopify / WooCommerce / etc.), `platform_version`, `plan`, `theme`, `theme_vendor` |
| Tech Stack | `technologies`, `installed_apps`, `installed_apps_names` |
| Reviews (7 platforms) | `judgeme_*`, `loox_*`, `okendo_*`, `rio_*`, `stamped_*`, `trustpilot_*`, `yotpo_*` (avg rating + review count each) |
| Sales Estimates | `estimated_monthly_sales`, `estimated_yearly_sales`, `estimated_monthly_visits`, `estimated_monthly_pageviews` |
| Social (6 platforms) | Facebook / Instagram / Pinterest / TikTok / Twitter / YouTube — URLs + follower counts + 30/90-day deltas |
| Sales Channels | `sales_channel_amazon`, `_ebay`, `_etsy`, `_doordash`, `_ubereats`, etc. |
| Spend | `monthly_app_spend`, `theme_spend` |

#### Freshness (verified via full scan over 4.53M rows)

| Date Field | Max Value |
|---|---|
| `created` | 2025-07-25 |
| `last_plan_changed` | 2025-07-08 |
| `last_platform_changed` | 2025-07-26 |
| `last_theme_changed` | 2025-07-26 |

Data stops at 2025-07-26; dump packaged 2025-07-30. **~9 months stale as of today.**

**Example row** (Golden Corral): $733M est. yearly sales, 30K combined social followers, full tech stack (Cloudflare / GA / HubSpot / etc.), phone numbers, social URLs.

---

## Cross-Dataset Signals

- **Linkable identifiers**: `linkedin_url` appears in Apollo (people + orgs), LinkedIn-PDL, Lakta (company), and StoreLeads. Domain/website also appears across all four. **A unified contact-graph join is technically feasible.**
- **Email coverage**: Apollo and LinkedIn-PDL have person emails; StoreLeads has store contact emails; Lakta has none.
- **Phone coverage**: Apollo (`person_phone`), LinkedIn-PDL (Mobile + Phone numbers), StoreLeads (store phones); Lakta has none.
- **Freshness ranking** (best → worst): StoreLeads (~9 months) ≫ Lakta (file 2 days old, content age unknown) ≫ Apollo / LinkedIn-PDL (5+ years).

---

## Verdict

| Dataset | Keep? | Rationale |
|---|---|---|
| **StoreLeads** | ✅ Yes | Only dataset clearly worth keeping — recent, rich, B2B, real commercial value |
| **Lakta** | ⚠️ Optional | Small enough to keep for free, but offers little over what's already public on getlatka.com |
| **Apollo** | ⚠️ Conditional | Stale for direct contact use, but durable signals (LinkedIn URL → name / gender / historical title) have niche enrichment value |
| **LinkedIn-PDL** | ⚠️ Conditional | Same as Apollo — stale contacts, but useful for identity resolution when you already have an identifier |

> **Legal note**: All four datasets carry legal exposure if productized into a user-facing API or service. Personal triage and internal research sits in a gray zone.
