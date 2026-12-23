# ClearFeed Data

**Zero-proxy, Pay-Per-Event public data feeds for hiring, pricing, and product catalogs — ready for Apify, n8n, Python, and MCP.**

Every actor runs pure HTTP (no headless browsers, no residential proxy fees, `$0` start fee) and works on the Apify Free Plan (`$5/mo` free credit).

## Live Apify Store Actors

| Actor | What It Extracts | Pay-Per-Event Pricing | Free Plan (`$5/mo`) |
|---|---|---|---|
| **[SmartRecruiters, Lever, Workday, Greenhouse, Ashby Jobs Scraper](https://apify.com/clearfeeddata/multi-ats-public-jobs-feed?fpr=dy207t)** | Unified jobs + disclosed salaries across SmartRecruiters, Lever (US/EU), Workday, Greenhouse (US/EU), and Ashby | `$0.75 / 1,000 jobs` (`$0.52` volume) | ~6,666 jobs |
| **[Shopify Price Drop, Sale Tracker, Discount & Stock Scraper](https://apify.com/clearfeeddata/shopify-public-catalog-tracker?fpr=dy207t)** | Store & `/collections/{handle}` price drops, active sales, `discountPct`, live stock booleans, and automatic `CATALOG_DIFF` alerts | `$0.40 / 1,000 variants` (`$0.28` volume) | ~12,500 variants |
| **[Workday Jobs & Careers Scraper — Salaries & Real Cities](https://apify.com/clearfeeddata/workday-public-jobs-feed?fpr=dy207t)** | Resolves Workday `"N Locations"` placeholders into real city names, ISO `postedDate`, and disclosed salaries | `$1.00 / 1,000 jobs` (`$0.70` volume) | ~5,000 jobs |
| **[Greenhouse Jobs & Salary Scraper (US & EU Boards)](https://apify.com/clearfeeddata/greenhouse-public-jobs-feed?fpr=dy207t)** | Automatic US → EU 404 failover, `first_published` recency filters, departments, and pay transparency bands | `$0.80 / 1,000 jobs` (`$0.56` volume) | ~6,250 jobs |
| **[Ashby Jobs & AI Startup Salary Scraper (AshbyHQ)](https://apify.com/clearfeeddata/ashby-public-jobs-feed?fpr=dy207t)** | Canonical `Remote/Hybrid/On-site`, disclosed startup compensation bands, and direct `applyUrl` | `$0.80 / 1,000 jobs` (`$0.56` volume) | ~6,250 jobs |

## Quickstarts & Resources

- **Open-Source Starter Repo (n8n JSONs, Python & MCP):** [clearfeeddata/apify-public-data-starters](https://github.com/clearfeeddata/apify-public-data-starters)
- **Technical Guides (DEV Community):** [dev.to/clearfeeddata](https://dev.to/clearfeeddata)
- **n8n Creator Profile:** [n8n.io/creators/clearfeeddata](https://n8n.io/creators/clearfeeddata)
- **Full Apify Store Profile:** [apify.com/clearfeeddata](https://apify.com/clearfeeddata?fpr=dy207t)

---
*Built and maintained by [ClearFeed Data](https://apify.com/clearfeeddata?fpr=dy207t). All actors run under `LIMITED_PERMISSIONS` on public JSON feeds with PII redaction enabled.*
