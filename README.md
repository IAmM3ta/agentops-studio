# Agent Ops Studio

Public marketing site for [agentops.studio](https://agentops.studio).

The site offers **LedgerWright / Spreadsheet Rescue**: AI-assisted bookkeeping and data-desk work for small businesses (contractors, trades, property managers, and similar). Supplier bills, receipts, and messy spreadsheets are cleaned, categorized, and tagged by job and cost type, then returned as CSV and Excel.

This repository is the website only. It is plain HTML and CSS, served free from GitHub Pages. There is no build step, no application source, and no secrets.

## File structure

| Path | What it is |
| --- | --- |
| `index.html` | The whole marketing page: hero, how it works, services and pricing, sample, FAQ, contact |
| `404.html` | Page shown for unknown addresses |
| `dashboard-intake/index.html` | Ops Dashboard Build intake (`/dashboard-intake/`): Starter $750 / Pro $1,500 pay buttons and a no-backend form that opens a prefilled email. In the sitemap |
| `dash/index.html` | Short address `/dash/` that redirects to `/dashboard-intake/`. `noindex`, not in the sitemap |
| `pricing/index.html` | Short address `/pricing/` that redirects to `/#pricing`. `noindex`, not in the sitemap. The nav still uses `/#pricing` so the click stays on the page |
| `teardown/index.html` | Short address `/teardown/` that redirects to `/#teardown`. `noindex`, not in the sitemap |
| `terms/radar-desk/index.html` | Radar Desk terms (`/terms/radar-desk/`). In the sitemap. The footer calls the link "Radar Desk terms" so it is not read as the terms for Spreadsheet Rescue |
| `rent-roll/index.html` | Rent-roll page for property managers (`/rent-roll/`, added 2026-11-23): what the LedgerWright `rentroll` profile checks, a fictional SAMPLE before/after, pricing, contact. In the sitemap. Keep claims in sync with the profile |
| `mixed-currency/index.html` | Mixed-currency bills page (`/mixed-currency/`, added 2026-11-25): per-currency totals with no conversion, a fictional SAMPLE before/after in USD, CAD, EUR, and GBP, pricing, contact. In the sitemap. Keep claims in sync with the engine's per-currency totals |
| `donor-list/index.html` | Donor-list page (`/donor-list/`, added 2026-11-26): nonprofit donor and gift list cleanup before year-end receipts, a fictional SAMPLE before/after from the engine's donors profile, pricing, contact, Service JSON-LD. In the sitemap. Keep claims in sync with the engine's `donors` profile |
| `job-cost/index.html` | Job-cost page for contractors (`/job-cost/`, added 2026-11-27): supplier bills sorted by job with jobs kept only where written, a fictional SAMPLE before/after from the engine's jobcost profile, pricing, contact, Service JSON-LD. In the sitemap. Keep claims in sync with the engine's `jobcost` profile |
| `1099-vendor-cleanup/index.html` | 1099-NEC vendor list cleanup landing page (`/1099-vendor-cleanup/`), fictional 15-vendor sample, FAQ + JSON-LD, downloadable `SAMPLE-1099-vendor-cleanup-fictional.csv`. In the sitemap |
| `contact-list/index.html` | Lead and contact list page (`/contact-list/`, added 2026-12-02): emails repaired only from the same row, suspect and missing emails flagged, duplicates shown and never merged, a fictional SAMPLE before/after from the engine's leads sample, live-run footnote for that sample only, pricing, contact, Service JSON-LD. In the sitemap. Keep claims in sync with the engine's `leads` mode |
| `samples/index.html` | Samples hub (`/samples/`, added 2026-11-28): one card per fictional SAMPLE before/after (job cost, donor list, rent roll, mixed currency, contact list) plus the Excel formula fix, each with who it's for, a link to that page's `#sample`, and direct download links to all five full fictional SAMPLE output CSVs (added 2026-12-24); what you send / what you get back in 48 hours; pricing; contact; CollectionPage JSON-LD. In the sitemap. Only say "checked against a live run" on cards whose page says so |
| `start/index.html` | Post-payment intake page (`/start/`): tells a paid Spreadsheet Rescue buyer what to send and how. `noindex`, not in the sitemap |
| `css/styles.css` | All presentation. Mobile-first |
| `assets/favicon.svg` | Icon used by modern browsers |
| `assets/favicon-32.png` | PNG icon |
| `assets/apple-touch-icon.png` | Icon for phones saving the site to the home screen |
| `assets/og.png` | Image used when the link is shared (1200×630) |
| `favicon.ico` | Fallback icon requested at the site root |
| `sitemap.xml` | Sitemap: homepage, `/dashboard-intake/`, `/rent-roll/`, `/mixed-currency/`, `/donor-list/`, `/job-cost/`, `/samples/`, `/bookkeepers/`, `/contact-list/`, `/excel-formula-fix/`, and `/terms/radar-desk/` (added 2026-12-16). `/start/`, `/dash/`, `/pricing/`, and `/teardown/` are noindex and left out |
| `robots.txt` | Crawler rules, points at the sitemap |
| `CNAME` | Custom domain. The file contains exactly `agentops.studio` |
| `.github/workflows/pages.yml` | Deploys the site to GitHub Pages on every push to `main` |
| `CHANGELOG.md` | Dated notes. This repo keeps an entry for each day the site changes |

Root-absolute paths (`/css/styles.css`, `/#pricing`) are used because the site is hosted at the domain root. Preview it with a local server, not by opening the HTML file directly.

## Preview locally

From the repository root:

```bash
python3 -m http.server 8080
```

Then open [http://127.0.0.1:8080/](http://127.0.0.1:8080/). The unknown-page layout is at [http://127.0.0.1:8080/404.html](http://127.0.0.1:8080/404.html). GitHub Pages will also serve `404.html` for missing paths once the site is published.

## Edit prices and copy

Almost everything a visitor reads is in `index.html`. `404.html` repeats the header, the Pay / Book link, and the copyright line. If you change one, change the other.

**Prices.** In `index.html`, search for the comment `PRICES`. The four catalog figures are:

- Starter (Spreadsheet Rescue): **$150**
- Standard: **$350**
- Premium: **$750**
- Monthly retainer: **from $750/mo, ask for a quote**

Those numbers appear three times. Update all of them together:

1. The visible cards in the pricing section
2. The footnote under the cards, if the Square checkout amount changes
3. The `application/ld+json` block in the document head (`price` and `minPrice`)

**Payment link.** Every Pay / Book button uses:

```text
https://square.link/u/rX4tuObB
```

Search for `square.link` and replace each one if the link changes. As of 2026-11-21 that Square page checks out **Spreadsheet Rescue at $150**, described there as one messy spreadsheet delivered within 48 hours. The Starter card and the turnaround answer repeat that 48-hour promise. If the Square offer changes, update the Starter card, the FAQ turnaround answer, the pricing footnote, and this README together. Standard, Premium, and the retainer tell the visitor to email first so the amount can be confirmed before they pay. Since 2026-11-23 their buttons are "Get a quote" mailto links, and their JSON-LD `url` points at `/#pricing`, because the one Square link only charges the $150 Starter.

**Contact.** The only public email is `robert@agentops.studio`. Search for `mailto:` in the HTML files.

**Email links and Cloudflare.** The domain is proxied by Cloudflare with Email Address Obfuscation on. That rewrites every visible address and every `mailto:` into `/cdn-cgi/l/email-protection`, then injects a decode script. On this zone both that path and the script return 404, so the contact links on the live site were broken. Each page that shows an email wraps its body in `<!--email_off-->` … `<!--/email_off-->`, which is Cloudflare's documented way to leave those addresses alone. Do not remove those comments, and do not paste the `/cdn-cgi/` path into a link. Addresses inside `<head>` and `<script>` are not rewritten; the comments are there for the addresses visitors can see and click.

**Sample.** The before/after table and the three example cards are fictional and say so in several places. Keep that label if you rewrite the rows. Do not replace them with a real client's file.

**Donor sample (added 2026-11-22).** `index.html` has a second sample at `#donors` for nonprofit gift exports, plus a FAQ answer. The rows follow the fictional `donors` profile sample in the private tool repo. Keep these limits in the copy: duplicates are linked not merged, doubtful gifts stay blank, each row reports receipt-readiness, and the service does not write receipts or edit a donor database. The footer links to `/#donors` (the header nav is unchanged). `sitemap.xml` lastmod is 2026-11-22.

**Naming.** Public copy uses only these names:

- Agent Ops Studio
- LedgerWright / Spreadsheet Rescue (product names)

**Brand-only (2026-12-04).** Per the owner's Dec 3, 2026 rule, the site is not publicly tied to any person. No personal name in copy, `meta name="author"` (it is "Agent Ops Studio"), schema.org (no `Person` / `founder` / `parentOrganization`), or mailto greetings ("Hi,", not "Hi <name>,"). Review wording says "a person reviews every file", which stays true: the work is AI-assisted and human-reviewed. `robert@agentops.studio` stays only as the contact mailbox address. The fictional sample donor is "Jordan Hale" (Jordy = Jordan), not a person behind the site. Public pages do not mention or link a parent brand.

Do not add a phone number, a street address, testimonials, client names, statistics, or certifications. Do not add third-party scripts, fonts, or trackers. The page loads one stylesheet and no JavaScript on purpose.

Package blurbs (what "a short stack" or "a larger desk" means) are the public description of the catalog. If the real scope of a tier is different, edit that card's paragraph. The page already says odd files are quoted before payment.

## Payment-to-delivery flow (added 2026-11-23)

1. Buyer clicks **Pay / Book** and pays $150 on the Square payment link.
2. Square redirects to **`https://agentops.studio/start/`**. This needs one setting in Square Dashboard: Payments > Payment links > (the Spreadsheet Rescue link) > Edit > *Redirect to a website after checkout* = `https://agentops.studio/start/`. Square's help notes some link types only offer the redirect in the Dashboard; if the existing link does not show the toggle, create a new "Collect a payment" link for $150 with the redirect on, then replace every `square.link` URL in this repo.
3. `/start/` tells the buyer to email the file to `robert@agentops.studio` with a prefilled subject (`Rescue intake - <name on Square receipt>`) and four questions. GitHub Pages cannot accept uploads, which is why intake is email, not a form.
4. As of 2026-12-16 every live Square link on the site, including the $250 Custom Build deposit (https://square.link/u/tVo4GYpe), redirects to `/start/`. The red "Just paid?" strip on the homepage still points there. The $295 Founding Bundle (https://square.link/u/gGVNbm1B) was taken off the page on 2026-12-16 because its own copy said "through December 9, 2026." Square was still accepting that $295 payment on the check date. Turn that link off in the Square dashboard. Do not put it back on the site. People who already paid still have instructions on `/start/` and in the `#upkeep` FAQ.
5. The homepage FAQ "I already paid. How do I send my file?" and the pricing footnote link to `/start/` for buyers who skip the redirect.

Keep the scope line on `/start/` (one source, about 200 rows or 25 documents, 1 revision, no advice, no live QuickBooks/Xero edits) in sync with the Starter card and the private delivery playbook.

## Ops Dashboard Build (added 2026-11-23)

- Homepage section `#dashboards` (nav link "Dashboards"): Starter $750 (1 page, up to 8 KPIs) and Pro $1,500 (up to 3 pages, 20 KPIs, weekly auto-refresh); 5 to 7 business days, 1 revision, up to 3 client-exported sources, no calls.
- Square links: Starter https://square.link/u/GcJ8BigP, Pro https://square.link/u/XYZYaCqO. Both redirect to `/start/`, which has an "Ops Dashboard" card pointing to `/dashboard-intake/`.
- `/dashboard-intake/` cannot receive posts or files (GitHub Pages is static). On submit, an inline script builds a plain-text email to the intake address, and the buyer attaches exports in their mail app. Answers over about 1,700 characters are copied to the clipboard instead of going into the mailto URL.
- `/dash/` is a static redirect to `/dashboard-intake/` (`dash/index.html`: instant replace, meta refresh, and a plain link). It is noindex and not in the sitemap.
- Keep prices in three places in sync: the `#dashboards` cards, the JSON-LD offers "Ops Dashboard Build, Starter/Pro", and `/dashboard-intake/`.

## LedgerWright templates (added 2026-11-23)

- Footer on the homepage, `/start/`, and `/dashboard-intake/`: a "Related sites" list to LedgerWright templates and MORPHOS. Do not add a parent-brand line or a link that ties the business to a person.
- `index.html#templates` (between `#dashboards` and `#radar-desk`): teaser for the do-it-yourself templates (Cash Flow $14, Bundle $24, Job-Cost $14). Each card has a "Buy on Gumroad" button and a "See the … tracker" link to the same product (Cash Flow https://ledgerwright.gumroad.com/l/cashflow-tracker, Bundle https://ledgerwright.gumroad.com/l/ledgerwright-bundle, Job-Cost https://ledgerwright.gumroad.com/l/job-cost-tracker). The Related sites "LedgerWright templates" link on the homepage, `/start/`, and `/dashboard-intake/` opens https://ledgerwright.gumroad.com/. These are not the Square Spreadsheet Rescue / dashboard links; do not place template Gumroad buttons next to those Square checkouts. Prices stay $14 / $24 / $14. GitHub Pages publishes only from `main`.
- As of 2026-11-24, homepage `makesOffer` also lists the three Gumroad templates (same names, prices, and URLs as the `#templates` buttons). Square service offers stay in that list too. JSON-LD has no `parentOrganization`.
- Social preview meta (2026-11-24): homepage and `/rent-roll/` have `twitter:image:alt` matching `og:image:alt`. `/dashboard-intake/` has Open Graph and Twitter card tags (it previously had none).

## Deploy

Pushes to `main` run `.github/workflows/pages.yml`. The workflow checks that `CNAME` is exactly `agentops.studio`, then runs:

1. `actions/configure-pages`
2. `actions/upload-pages-artifact` (the repository root)
3. `actions/deploy-pages`

You can also run it by hand from the Actions tab (`workflow_dispatch`).

**One-time Pages setup** (a person with admin access on the repository):

1. Settings → Pages → Build and deployment → Source: **GitHub Actions**.
2. After the first successful deploy, set the custom domain to `agentops.studio`. The `CNAME` file in the repo does not, by itself, register the domain in the Pages settings.
3. When the certificate is ready, enforce HTTPS.

Until the custom domain is attached, GitHub may also offer the project URL `https://iamm3ta.github.io/agentops-studio/`. Styles and images on this site use root paths, so use the custom domain (or a local server) to review the design. The project URL under `github.io` will not find `/css/styles.css`.

## DNS

At the registrar for `agentops.studio`:

**Apex (`@`) — four A records**

- `185.199.108.153`
- `185.199.109.153`
- `185.199.110.153`
- `185.199.111.153`

**`www` — one CNAME**

- `www` → `iamm3ta.github.io`

Point `www` at `iamm3ta.github.io`, not at the repository name and not at a `*.github.io` host that includes the project. GitHub redirects between the apex and `www` once both are in place. The domain written in `CNAME` (the apex, `agentops.studio`) is the one visitors should see.

Remove any old A, AAAA, or CNAME records on `@` and `www` that point somewhere else. A proxy that terminates HTTPS in front of GitHub Pages will fight the certificate GitHub issues. Leave the records as DNS only.

GitHub's own Pages docs also list AAAA (IPv6) records. Check those docs before adding any, in case the addresses have changed, and keep the four A records above either way.

Verify the domain in the GitHub account or organization Pages settings and add the TXT record GitHub shows you. That stops another project from claiming `agentops.studio`.

DNS changes can take a while to show up everywhere. After they do, confirm:

```bash
dig +short agentops.studio A
dig +short www.agentops.studio CNAME
```

The A lookup should list the four addresses above. The CNAME lookup should end at `iamm3ta.github.io`.

## Changelog

- 2026-12-30: 1099 vendor export checklist and blank CSV template on `/1099-vendor-cleanup/#prepare-export`; new 1099 SAMPLE section on `/bookkeepers/` linking to that service.
- 2026-12-29: 1099 page corrected to the $2,000 threshold for 2026 payments (copy, FAQ + JSON-LD, sample table, SAMPLE CSV, one-pager); new threshold FAQ; homepage 1099-season callout (remove after Jan 31, 2027).
- 2026-12-28: printable SAMPLE one-pager at `/1099-vendor-cleanup/sample-one-pager.html` (from ledgerwright-desk proposal pack) linked from the 1099 page; FAQPage JSON-LD synced to all five visible FAQ entries.

This repo follows a daily-commit practice. When you change the site, add a dated entry at the top of `CHANGELOG.md` for that day, then commit. Newest entries go first. One entry can cover several commits made on the same day.

Latest (2026-12-24): `/samples/` hub cards now link directly to all five downloadable fictional SAMPLE output CSVs (`job-cost`, `donor-list`, `rent-roll`, `mixed-currency`, `contact-list`) so prospects can open any profile's output in Excel or Google Sheets in one click. Keep them fictional; never put a client file in `samples/`.

Earlier (2026-12-23): `/contact-list/` links a downloadable full SAMPLE output CSV (`samples/SAMPLE-contact-list-cleaned-fictional.csv`, 47 fictional lead rows, copied from the LedgerWright `leads` sample), completing downloadable fictional SAMPLE CSVs across all five LedgerWright sample pages. Keep it fictional; never put a client file in `samples/`.

Earlier (2026-12-22): `/mixed-currency/` links a downloadable full SAMPLE output CSV (`samples/SAMPLE-mixed-currency-cleaned-fictional.csv`, 6 fictional bills across 4 currencies, copied from the LedgerWright `currency` sample). Keep it fictional; never put a client file in `samples/`.

Earlier (2026-12-21): `/donor-list/` links a downloadable full SAMPLE output CSV (`samples/SAMPLE-donor-list-cleaned-fictional.csv`, 16 fictional gift rows, regenerated from the LedgerWright `donors` sample with the page's Jordan/Jordy Hale fictional donor rename). Keep it fictional; never put a client file in `samples/`.

Earlier (2026-12-18): `/job-cost/` links a downloadable full SAMPLE output CSV (`samples/SAMPLE-job-cost-cleaned-fictional.csv`, 11 fictional line items across 5 bills, copied from the LedgerWright `jobcost` sample). Keep it fictional; never put a client file in `samples/`.

Earlier (2026-12-17, later): `/rent-roll/` links a downloadable full SAMPLE output CSV (`samples/SAMPLE-rent-roll-cleaned-fictional.csv`, fictional, regenerated from the LedgerWright sample). Keep it fictional; never put a client file in `samples/`.

Earlier (2026-12-17): titles are 60 characters or fewer and meta descriptions are 160 or fewer. `/samples/` names Agent Ops Studio, and the service pages link it from the body. Mailto links stay inside `<!--email_off-->` so Cloudflare does not turn them into a 404.

Earlier (2026-12-16, later): `/dashboard-intake/` has a "Before you pay" FAQ (`#dash-faq`) with matching FAQPage JSON-LD; keep the two word-for-word in sync and only restate what the page already promises.

Earlier (2026-12-16): `/pricing/`, `/teardown/`, and `/dash/` are real pages (the first two jump to the homepage sections, `/dash/` jumps to `/dashboard-intake/`). The $295 Founding Bundle is off the page because its window ended December 9, 2026. Homepage `#radar-desk` sells the $19 one-time pack. `/terms/radar-desk/` is in the sitemap.

Previous (2026-12-15): `404.html` lists every topic page under "Looking for one of these?"; when a topic page is added or renamed, update that list along with `sitemap.xml`.

Previous (2026-12-14): `/excel-formula-fix/` has a six-question small-business FAQ (#ff-faq) appended to its FAQPage JSON-LD; keep the two in sync, and keep answers to what the page offers (free 20-row fix, PREVIEW before paying, no logins, never a value typed over a formula, bigger workbooks quoted first, 7-day deletion, listed prices).

Previous Latest (2026-12-13): `/mixed-currency/` has a six-question FAQ (#fx-faq) with matching FAQPage JSON-LD; keep the two in sync, and keep answers to what the invoices flow does (per-currency totals, never converted, no-currency bills booked as USD unflagged, credits never netted across currencies, listed prices).

Previous Latest (2026-12-12): `/contact-list/` has a six-question FAQ (#cl-faq) with matching FAQPage JSON-LD; keep the two in sync, and keep answers to what the leads flow does (export in, no CRM logins, no lookups, no deliverability check, never merged, listed prices).

Previous Latest (2026-12-11): `/job-cost/` FAQ (#jc-faq) grows to seven questions (job-name grouping and cost by job) with matching FAQPage JSON-LD; keep answers to what the jobcost profile does (grouping only by job id or identical text, no estimates, budgets, or markup).

Previous (2026-12-10): `/donor-list/` has a six-question FAQ (#dn-faq) with matching FAQPage JSON-LD; keep the two in sync, and keep answers to what the donors profile does (export in, no logins or imports, never merged, receipt check not receipts, credits flagged, listed prices). Previous (2026-12-09): `/bookkeepers/` has a six-question FAQ (#bk-faq) with matching FAQPage JSON-LD; keep the two in sync, and keep answers to what the invoices flow does (export in, no logins, blank-and-flag, per-currency totals, listed prices). Previous (2026-12-06): `/job-cost/` has a five-question FAQ (#jc-faq) with matching FAQPage JSON-LD; keep the two in sync, and keep answers to what the jobcost profile does (jobs only as written, no software logins, scans quoted first, listed prices). Previous (2026-12-03): the homepage pricing section shows a collapsible SAMPLE quote (fictional rent roll and contact list, Standard $350), and the Standard, Premium, and retainer "Get a quote" buttons open an email prefilled with the four questions a quote needs. Keep the SAMPLE quote in sync with the private engine's `quotes/standard-rent-roll-and-contacts.email.md`; it must use only the listed prices and never promise logging in, importing, reconciling, or merging. Previous (2026-12-02): new `/contact-list/` page for lead sheets and contact lists (event venues, agencies, real estate teams, small offices), a sixth card on `/samples/`, and a footer link on every page; claims limited to the engine's `leads` mode (see the comment at the top of the page). Previous (2026-12-01): new `/bookkeepers/` page for bookkeepers and small accounting firms (copy limited to what the engine does today; see the comment at the top of the page). Previous (2026-11-30): the homepage `#teardown` section shows a collapsible SAMPLE teardown reply on the fictional rent roll. Keep it in sync with the private engine's `teardown/rentroll_export.email.md`; it must only show checks the drafter runs.

## What this repo is not

- Not the LedgerWright program. Do not commit its source.
- Not a place for API keys, tokens, or `.env` files.
- Not a form backend. Contact is a `mailto:` link to `robert@agentops.studio`.

## Mixed-currency bills page (added 2026-11-25)

- `/mixed-currency/` sells cleanup of bills in more than one currency. Its claims come from the LedgerWright engine's per-currency totals (shipped 2026-11-24): open, billed, and credit totals are kept per currency code, nothing is converted, and there is never a cross-currency grand total. The SAMPLE table matches the engine's fictional `samples/currency_invoices.txt` and its stand-in output. Don't add exchange-rate conversion, FX, or accounting-software posting to the copy unless the engine gains them. The homepage FAQ and the footers link to it.
- `/donor-list/` sells donor and gift list cleanup to nonprofits (added 2026-11-26). Its claims come from the LedgerWright `donors` profile: duplicates and households linked, never merged; pledges and unclear amounts or dates left blank; hard vs soft credit left to a person on DAF or matching rows; receipt ready yes/no with blockers. The SAMPLE table matches the engine's fictional `samples/donors_export.txt`; a live grok-4.5 run on 2026-11-26 matched the stand-in, which is the only basis for the page's "checked against a live run" line. Don't claim receipt writing, tax advice, or donor-database import. The homepage `#donors` section, donor FAQ, and footers link to it.
- `/job-cost/` sells sorting contractor bills by job (added 2026-11-27). Its claims come from the LedgerWright `jobcost` profile: a job is kept only where the bill writes it; untagged lines are marked missing and flagged to assign by hand; grouping only by matching job number, PO, or identical text (never a street number), always printed; cost by job from stated or computed line amounts only, credits subtract, "at least" when a line is unvalued; ambiguous quantity × price not computed. The SAMPLE table matches the engine's fictional `samples/jobcost_scraps.txt` and its stand-in output; a live grok-4.5 run on 2026-11-21 kept the same jobs, grouping, blank rental job, PEX review line, and cost by job, which is the only basis for the page's "checked against a live run" line. The page quotes no open-balance total, because the live run's differed. Don't claim QuickBooks or job-software import, photo/scan reading, WIP, or estimates vs actuals. The homepage `#sample` and `#proof` buttons, a homepage FAQ, and footers link to it.
- `/samples/` is the hub to link in replies and posts (added 2026-11-28). It holds no sample data of its own: each card summarizes a page that already shows the fictional before/after and links its `#sample`. When a sample page changes, re-check its card. Only the job-cost, donor-list, and rent-roll cards say "checked against a live run"; the mixed-currency sample is stand-in only, and the formula fix card claims no sample. The homepage `#sample` button and every footer link to it. Job-cost, donor-list, rent-roll, mixed-currency, contact-list, the formula fix, bookkeepers, and the dashboard intake also link it in the body. The page names Agent Ops Studio, not Spreadsheet Rescue.
- `/rent-roll/` gained a "checked against a live run" footnote on 2026-11-27, based on the engine's live rentroll run that day (LIVE-RUN.md). It says the live model read unit 302's rent correctly, so the 302 flag on the page is a stand-in slip the checks catch.

## Structured data (added 2026-11-29)

2026-12-05: `/rent-roll/` also carries FAQPage JSON-LD that mirrors its visible #rr-faq section word for word; edit both together.

- Homepage: `ProfessionalService` JSON-LD (offers) plus `FAQPage` JSON-LD built from the visible `#faq` entries. When you edit an FAQ answer, edit the matching `"text"` in the FAQPage block too (it must match the page). The Founding Bundle upkeep question stays out of that block. New sales closed December 9, 2026; the visible answer is only for people who already paid.
- `/job-cost/`, `/donor-list/`, `/rent-roll/`, `/mixed-currency/`: `Service` JSON-LD with the $150 Starter offer only. `/samples/`: `CollectionPage`. `/excel-formula-fix/`: its own offers and FAQ.
- Check after an edit: every `application/ld+json` block must parse as JSON (`python3 -c` with `json.loads`), and the Rich Results Test at search.google.com/test/rich-results should show no errors.
