# Changelog

## Scope

Agent Ops Studio offers LedgerWright templates, Spreadsheet Rescue, and custom business dashboards. Public pages are brand-only (no personal name, no parent-brand link) since 2026-12-04. Constraints: $0 spend freeze (free Vercel and Neon tiers only; no paid services, domains, or API runs without the owner's OK). Cold email goes out at 2 first touches per day, sent by the owner (drafts prepared in the private kit).

## 2026-12-25

### Added

- `/1099-vendor-cleanup/`: dedicated landing page for LedgerWright's offline `vendors1099` profile (1099-NEC vendor master cleanup for bookkeeping, CAS, and fractional CFO firms ahead of Jan 31), featuring a fictional before/after table, 5-question FAQ with `FAQPage` JSON-LD, consistent catalog pricing (Starter $150 on Square; Standard $350, Premium $750, Retainer from $750/mo via `robert@agentops.studio`), and no overstated claims (offline format/completeness checks only; no IRS e-filing or TIN Matching API).
- `samples/SAMPLE-1099-vendor-cleanup-fictional.csv`: full fictional 15-vendor, 18-column output CSV audited against `ledgerwright-desk/sample_output/vendors1099/cleaned.csv`, linked for direct download on `/1099-vendor-cleanup/` and on a new seventh card on `/samples/`.
- Added `https://agentops.studio/1099-vendor-cleanup/` to `sitemap.xml` and updated `/samples/` `lastmod` to `2026-12-25`.

## 2026-12-24

### Added

- `/samples/`: direct download links on all five LedgerWright sample cards (job cost 11×21, donor list 16×26, rent roll 15×26, mixed currency 6×17, and contact list 47×13) pointing to their full fictional `SAMPLE-*-cleaned-fictional.csv` files in `/samples/`, so prospects sent to the Samples hub can open any output CSV in Excel or Google Sheets in one click. Fictional data only; no prices, claims, or Square links changed.

## 2026-12-23

### Added

- `/contact-list/`: a download link under the sample table for the full fictional output file, `samples/SAMPLE-contact-list-cleaned-fictional.csv` (47 fictional lead rows, all 13 columns the tool writes, including `email_status`, `issues`, and `match_key`). Completes downloadable fictional SAMPLE CSVs across all five LedgerWright sample pages so prospects can open the exact output format in Excel or Google Sheets before sending a real file. Fictional data only; no prices, claims, or Square links changed.

## 2026-12-22

### Added

- `/mixed-currency/`: a download link under the sample table for the full fictional output file, `samples/SAMPLE-mixed-currency-cleaned-fictional.csv` (6 fictional bills across USD, EUR, GBP, and CAD, all 17 columns the tool writes, including `currency`, `status`, `amount_paid`, `balance_due`, `flags`, and `needs_review`). Prospects paying foreign vendors can open it in Excel or Google Sheets before sending a real file. Fictional data only; no prices, claims, or Square links changed.

## 2026-12-21

### Added

- `/donor-list/`: a download link under the sample table for the full fictional output file, `samples/SAMPLE-donor-list-cleaned-fictional.csv` (16 fictional gift rows, all 26 columns the tool writes, including `credit_type`, `receipt_ready`, `receipt_blockers`, `household_key`, `match_reason`, and `needs_review`, with no `unknown` lead-only columns after today's LedgerWright update). Nonprofits can open it in Excel or Google Sheets before sending a real file. Fictional data only; no prices, claims, or Square links changed.

## 2026-12-18

### Added

- `/job-cost/`: a download link under the sample table for the full fictional output file, `samples/SAMPLE-job-cost-cleaned-fictional.csv` (11 fictional line items across 5 supplier bills, all 21 columns the tool writes, including `job`, `job_key`, `job_status`, `cost_type`, `flags`, and `needs_review`). Contractors can open it in Excel or Google Sheets before sending a real file. Fictional data only; no prices, claims, or Square links changed.

## 2026-12-17

### Added (later, daily launch routine)

- `/rent-roll/`: a download link under the sample table for the full fictional output file, `samples/SAMPLE-rent-roll-cleaned-fictional.csv` (15 rows, every column the tool writes). Prospects can open it in Excel or Sheets before sending a real file. It comes from today`s LedgerWright rent-roll update: the lead-only `source` and `interest` columns are now blank instead of "unknown" on every tenant row. Fictional data only; no prices, claims, or Square links changed.

### Changed

- Titles and meta descriptions now fit a search result: every `<title>` is 60 characters or fewer, and every meta description is 160 or fewer. Open Graph and Twitter titles and descriptions that were over those limits were shortened with them. Wording stays on the same offer (what gets cleaned, the limit, the price).
- `/samples/` no longer calls the work Spreadsheet Rescue. The title, description, intro, legal line, and structured data name Agent Ops Studio, matching the brand on the rest of the site.
- Job-cost, donor-list, rent-roll, mixed-currency, contact-list, formula-fix, bookkeepers, and dashboard intake each link `/samples/` from the page body, next to the sample they already show.
- Mailto links are wrapped in Cloudflare's `email_off` comments. Email obfuscation on the live zone rewrites `mailto:` into `/cdn-cgi/l/email-protection`, and both that path and the decode script return 404. The comments leave a real mailto in the HTML. Prices, Square links, and claims are unchanged.

## 2026-12-16

### Added (later, daily launch routine)

- `/dashboard-intake/`: a "Before you pay" FAQ (`#dash-faq`, 7 questions) under the intake form, plus matching FAQPage JSON-LD in the head. It was the highest-priced page ($750 / $1,500) and the only topic page with no FAQ. Answers restate only what the page already says: no logins (exports or a view-only link), Starter vs Pro scope, send the form first if unsure, 5 to 7 business days with one revision and no calls, Google Sheets + Looker Studio set up for the Google account named in the form, not accounting or tax advice, and what to strip from files. The page's header "FAQ" link now jumps to `#dash-faq` instead of leaving for `/#faq`.

### Added

- `/dash/` redirects to `/dashboard-intake/` (the short path was a 404). `/pricing/` redirects to `/#pricing` and `/teardown/` redirects to `/#teardown`. All three are `noindex` and left out of the sitemap. The header still links the homepage sections directly.
- Homepage `#radar-desk`: a $19 one-time Radar Desk card for https://ledgerwright.gumroad.com/l/onowsu. Checked live the same day (HTTP 200, title "Radar Desk: Attention-Theme Outcome Record + Methodology (Nov 21 – Dec 3, 2026)", price $19). Copy stays research-only: not investment advice, no picks, no positions. This is the one-time pack, not the $19/month briefing in the terms.
- `sitemap.xml` lists https://agentops.studio/terms/radar-desk/.
- `/start/` now has Open Graph and Twitter card tags. It stays `noindex`.

### Changed

- Founding Bundle ($295) is off the homepage and out of the offer JSON-LD. The page and the checkout both said the window ran through December 9, 2026, and today is past that. `/start/` and the `#upkeep` answer still tell someone who already paid what they get. Square was still accepting the $295 link on this date; turning that link off is a Square dashboard step, not a file in this repo. Custom Build ($500, $250 deposit), Starter $150, Standard $350, Premium $750, retainer from $750/mo, dashboards $750 / $1,500, formula fix $10 / $25 / $50, and the template prices are unchanged.
- Homepage meta, Open Graph, and Twitter descriptions still say From $150 and now also say a broken formula can be seen fixed before you pay, from $10.
- The footer link labeled "Terms" on the homepage and on `/terms/radar-desk/` is now "Radar Desk terms". It still points at `/terms/radar-desk/`.
- `404.html` recovery list adds Pricing and the free teardown.

## 2026-12-15

### Added

- `404.html`: a "Looking for one of these?" list under the homepage/contact buttons with links to every topic page (/excel-formula-fix/, /rent-roll/, /bookkeepers/, /contact-list/, /donor-list/, /job-cost/, /mixed-currency/, /dashboard-intake/, /samples/), so a mistyped or old link from an email or reply lands one click from the right sample instead of a dead end. Plain links only; no new claims, prices, or payment links. Two small rules in `css/styles.css` (`.missing-heading`, `.missing-links`). 404 stays out of the sitemap.

## 2026-12-14

### Added

- `/excel-formula-fix/`: a small-business FAQ section (#ff-faq) with six questions owners and ops people ask before sending a broken sheet (free look first: one problem in 20 rows free, PREVIEW screenshots, $10/$25/$50 paid only after the preview; what breaks are fixed, including #REF!, #N/A lookups, #VALUE!/#DIV/0!/#SPILL!, SUMIFS that miss rows, dates as text, IMPORTRANGE and links to another workbook re-pointed when the source is sent; no Microsoft 365/OneDrive/Google logins, a copy or view-only link, worked on as a copy; nothing made up, the formula is fixed and a value is never typed over it, missing lookup values and gone links named instead; bigger workbooks quoted first, $150 Starter, Standard $350, Premium $750, retainer from $750/mo by email first; data handling, person reviews every file, 7-day deletion, NDA), appended to the page's existing FAQPage JSON-LD (now 12 questions). The header FAQ link on that page now jumps to it. Sitemap lastmod for /excel-formula-fix/ set to 2026-12-14. Matches the desk's new formula-fix reply kit; prices and Square links unchanged.

## 2026-12-13

### Added

- `/mixed-currency/`: a mixed-currency FAQ section (#fx-faq) with six questions importers, agencies, and online shops ask before sending foreign-supplier bills (free 20-bill teardown first; "convert to USD?" answered no, totals per currency, no invented rate; European 1.450,00 amounts read and noted on the row; a bare $ kept as CAD only when CAD is written, with the plain limit that a bill with no currency is booked as USD and not flagged; deposits subtracted and credit notes kept negative in their own currency, never netted across currencies; monthly stacks quoted first at the listed prices, scans quoted first, 14-day deletion and NDA), plus matching FAQPage JSON-LD. The header FAQ link on that page now jumps to it. Sitemap lastmod for /mixed-currency/ set to 2026-12-13. Matches the desk's new mixed-currency reply kit; prices unchanged.

## 2026-12-12

### Added

- `/contact-list/`: a contact-list FAQ section (#cl-faq) with six questions venues, agencies, and real estate teams ask before sending a list (free 20-row teardown first; HubSpot/Mailchimp/CRM through an export with no logins, they import; "which emails work?" answered plainly as a format check with no mailbox or deliverability check; no lookups, repairs only from the same row; duplicates shown by match key and never merged; big multi-sheet lists quoted first at the listed prices, plus 14-day deletion and NDA), plus matching FAQPage JSON-LD. The header FAQ link on that page now jumps to it. Sitemap lastmod for /contact-list/ set to 2026-12-12. Matches the desk's new contact-list reply kit; prices unchanged.

## 2026-12-11

### Added

- `/job-cost/`: two more FAQ answers in #jc-faq, with matching FAQPage JSON-LD (now seven questions): how jobs written several ways are grouped (only by an exact job number such as J-118, PO 2207, or Job #44, or identical text; the original text is kept on every line) and what each job cost (eight cost types, cost-by-job totals with credits subtracted, per currency, "at least" when a line can't be valued, ambiguous quantity x price flagged not computed; no estimates, budgets, or markup). Matches the jobcost profile and the desk's new contractor reply kit; no new claims, prices unchanged. Sitemap lastmod for /job-cost/ updated.

## 2026-12-10

### Added

- `/donor-list/`: a nonprofit FAQ section (#dn-faq) answering the six questions nonprofits raise before sending a donor file in receipt season (free 20-row teardown first, Bloomerang/DonorPerfect/Little Green Light via the export with no logins or imports, duplicate donors and households never merged, receipt-ready check but no receipts written or sent and no tax advice, pledges/DAF grants/soft credits flagged and never decided for them, large lists quoted by email first at the listed prices plus 14-day deletion and NDA), plus matching FAQPage JSON-LD. The header FAQ link on that page now jumps to it. Sitemap lastmod for /donor-list/ set to 2026-12-10.

## 2026-12-09

### Added

- `/bookkeepers/`: a bookkeeper FAQ section (#bk-faq) answering the six questions bookkeepers and small accounting firms raise before sending a client file (free 20-row teardown first, QuickBooks/Xero via the export with no logins and one row per line item, nothing made up (blank-and-flag, every repair listed, person reviews), CAD/EUR bills totaled per currency and never converted, monthly multi-client work and scans quoted by email first at the listed prices, what client data to remove plus 14-day deletion and NDA), plus matching FAQPage JSON-LD. The header FAQ link on that page now jumps to it. Sitemap lastmod for /bookkeepers/ set to 2026-12-09.

## 2026-12-06

### Added

- `/job-cost/`: a job-cost FAQ section (#jc-faq) answering the five questions contractors and construction bookkeepers raise before sending bills (free before/after teardown first, jobs never guessed, QuickBooks/job-costing software via the exported file with no logins, scanned bills quoted first, several jobs or a month of bills priced by email first), plus matching FAQPage JSON-LD. The header FAQ link on that page now jumps to it. Sitemap lastmod for /job-cost/ set to 2026-12-06.

## 2026-12-05

### Added

- `/rent-roll/`: a rent-roll FAQ section (#rr-faq) answering the five questions property managers raise before sending a file (free 20-row teardown first, which software exports work, no merging or "fixing", no scanned images, multi-property pricing), plus matching FAQPage JSON-LD. The header FAQ link on that page now jumps to it. Answers repeat only what the page already says the rentroll profile does. Sitemap lastmod for /rent-roll/ set to 2026-12-05.

### Changed

- Homepage "See the … tracker" buttons now open the matching LedgerWright product on https://ledgerwright.gumroad.com/ (Cash Flow, Bundle, Job-Cost). The Related sites "LedgerWright templates" link on the homepage, `/start/`, and `/dashboard-intake/` opens the shop at https://ledgerwright.gumroad.com/. Prices, labels, and other links are unchanged.

## 2026-12-04

### Changed

- Removed every parent-brand mention and link from public pages, structured data, the README, and this changelog. The header no longer has a parent-brand subtitle; the contact identity list is Agent Ops Studio only; the copyright line is "© 2026 Agent Ops Studio"; the footer legal line ends "a data-desk service of Agent Ops Studio."; homepage JSON-LD no longer has a `parentOrganization`; the "part of …" footer block is gone. A short "Related sites" list on the homepage, `/start/`, and `/dashboard-intake/` still links LedgerWright templates and MORPHOS. Prices, claims, Square links, `CNAME`, and DNS are unchanged.
- Fictional sample donor renamed from a previously used first name to "Jordan Hale" / "Jordy Hale" (same nickname-duplicate demonstration) on `/`, `/donor-list/`, and in this README.
- Brand-only public pages (owner rule of 2026-12-03: the web businesses are not publicly tied to him as a person). On `/`, `/job-cost/`, `/bookkeepers/`, `/mixed-currency/`, `/rent-roll/`, `/samples/`, `/donor-list/`, `/contact-list/`, and `/excel-formula-fix/`: `meta name="author"` is now "Agent Ops Studio"; the homepage JSON-LD drops the `founder` `Person` (the `ProfessionalService` "Agent Ops Studio" stays, JSON-LD still parses on every page); the review lines ("... reviews every file", "... reads every one", "reviewed by ...") now say "a person" (still true: AI-assisted, human-reviewed); prefilled mailto bodies start "Hi," with no name. HTML comments in the source now say "owner" instead of a name, and each edited page carries a comment noting the rule. 404 and terms pages had no personal name.
- `sitemap.xml`: lastmod 2026-12-04 for the edited pages, including `/dashboard-intake/`. README naming rules updated.

### Unchanged

- `robert@agentops.studio` stays as the contact mailbox. Prices (Starter $150 via Square, Standard $350, Premium $750, retainer from $750/mo email first), Square links, claims, features, `CNAME`, Pages settings, and DNS.

## 2026-12-03

### Added

- Security hardening (branch `security-hardening`, not live until merged): `/.well-known/security.txt` (contact `robert@agentops.studio`, expires 2027-11-30), a Content-Security-Policy meta tag and a `referrer` meta on every HTML page, and `include-hidden-files: true` on the Pages artifact upload so the well-known file is actually published. Intake form CSS moved from an inline `<style>` block into `css/styles.css` so the policy can use `style-src 'self'`. `script-src` still allows `'unsafe-inline'` for JSON-LD and the intake mailto helper. No third-party scripts, fonts, or analytics. `target=_blank` links already had `rel="noopener noreferrer"`. Real HTTP security headers (HSTS, X-Frame-Options, X-Content-Type-Options, header CSP, Referrer-Policy, Permissions-Policy) cannot be set on GitHub Pages and are unchanged.

### Changed

- Homepage hero: added a third ghost button, "One broken formula? Fixed from $10, pay after you see it", linking `/excel-formula-fix/`. Before, the hero's only paid button was "Pay / Book" to the $150 Spreadsheet Rescue Square link, and the $10/$25/$50 pay-after-preview offer was reachable only from the teardown section and the footer. Square cannot be shown as "working" without a real payment; the four formula-fix Square links were fetched on Dec 3 and each loads a checkout with `storeIsAcceptingPayments: true` ($10 / $25 / $50 / $150). Revert: delete the one button line.

- Homepage `#pricing`: a collapsible "See a SAMPLE quote (fictional rent roll and contact list, Standard $350)" under the tiers, so a visitor who is bigger than Starter sees exactly what a quote looks like before writing in: what was sent, the package and fixed price, timing, a 14-day price hold, what comes back per file, what is not included (no logging in, importing, categorizing or reconciling accounts, or advice), and the next step (a payment link for exactly that amount after a yes). Labeled SAMPLE, fictional, links `/rent-roll/#sample` and `/contact-list/#sample`. The text comes from the private engine's new offline quote drafter (`tools/quote.py`) run on the fictional samples, with file names replaced by plain labels. Reuses the teardown example styles (keyboard focus outline on the summary).

### Changed

- The Standard, Premium, and Monthly retainer "Get a quote" buttons now open an email prefilled with the four questions a quote needs (what the files are, roughly how many rows or documents, one time or every month, when it's needed back) and a line saying no attachment is needed yet. Before, they opened a blank email with only a subject, which made the visitor guess what to write.
- `sitemap.xml`: homepage lastmod 2026-12-03.

### Unchanged

- Prices (Starter $150 is the only amount the Square link charges; Standard $350, Premium $750, retainer from $750/mo email first), Square links (including the $10 / $25 / $50 links on `/excel-formula-fix/`), the Founding Bundle line, Gumroad links, `CNAME`, Pages settings, and DNS. No address, phone, or secret was added.

## 2026-12-02

### Added

- `/contact-list/`: a page for lead sheets and contact lists, written for the next cold-email targets (event venues, marketing agencies, real estate teams, small offices). Who sends these, what the cleanup repairs (only from the same row, labeled "repaired") and what it flags instead of guessing (suspect or missing emails, duplicates shown with a shared match key and never merged, dates that aren't a real day left blank), what you send and get back, a fictional SAMPLE before/after of 7 of the 47 rows from the engine's `samples/messy_leads.csv` and stand-in output, three worked examples (a planted instruction ignored, a cut-off address completed from the same row, a colleague kept apart from a duplicate), formula-safe CSV note, a live-run footnote limited to what the 17 Nov 2026 live run of the same file showed, the same pricing, the free teardown link, and contact. Service JSON-LD with a BusinessAudience. A source comment lists the engine behaviour the copy relies on and the claims it must not make (no CRM login, no email pinging, no enrichment, no merging).
- `/samples/`: sixth card "Lead sheet and contact list" and ItemList entry; "Five" → "Six" in the heading and share text. Homepage "See all six samples" and the teardown "Works for" line links lead and contact lists to the new page.
- Note: `contact-list/index.html` itself first went live in `ead04e6` (the Founding Bundle commit picked up the in-progress file from the shared checkout). Its content is the page described here; this entry and the links below ship it properly.
- Footer link "Contact lists" on the homepage and every vertical page; `sitemap.xml` entry (lastmod 2026-12-02) and `/samples/` lastmod.

### Changed

- Founding Bundle ($295, https://square.link/u/gGVNbm1B) window extended from Dec 1 to Dec 9, 2026 (first 5 clients), so the homepage no longer shows an expired offer next to a live checkout. Visible line, Offer JSON-LD description, and the source comments updated. Decided by Monetizer during the 2026-12-02 revenue audit.
- Scope note above: cold email is no longer on hold.

### Fixed

- Removed the dead LiTHOS footer link (`https://iamm3ta.github.io/lithos-studio/` returns 404 because the lithos-studio repo is private) from the related-sites footer list on the homepage, `/start/`, and `/dashboard-intake/`. No other links, prices, or copy changed.

### Unchanged

- Prices (Starter $150 is the only amount the Square link charges; Standard $350, Premium $750, retainer from $750/mo email first), Square links (including the $10 / $25 / $50 links on `/excel-formula-fix/`), Gumroad links, `CNAME`, Pages settings, and DNS. No address, phone, or secret was added.

## 2026-12-01

### Added

- `/bookkeepers/`: a page written for bookkeepers and small accounting firms (most of the cold-email list, whose follow-ups go out this week). What they send (vendor bills and invoice scraps, vendor and contact lists with duplicates, contractor, multi-currency, nonprofit, and property-management client files), what comes back in 48 hours, how it fits their work (they keep the client and import after review; we never log in to QuickBooks, Xero, or a client system; no categorizing or reconciling), the free 20-row teardown, and the same prices. Each file type links the fictional SAMPLE page that already shows it. Service JSON-LD with a BusinessAudience. A source comment lists the engine features the copy relies on and the claims it must not make (no white-label, 1099 prep, reconciliation, or categorizing).
- Footer link "For bookkeepers" on the homepage and `/samples/`; `sitemap.xml` entry (lastmod 2026-12-01).

### Unchanged

- Prices (Starter $150 is the only amount the Square link charges; Standard $350, Premium $750, retainer from $750/mo email first), the Square links, `CNAME`, Pages settings, and DNS. No address, phone, or secret was added.

## 2026-11-30

### Added

- Homepage `#teardown`: a collapsible "See a SAMPLE teardown reply (fictional rent roll, 15 rows)" under the teardown list, so a visitor sees exactly what comes back before sending rows: six findings with row numbers (possible duplicate rows shown, not merged; hedged and two-figure cells left blank; a planted instruction ignored; an impossible date), three mechanical date fixes, and the fixed price. Labeled SAMPLE, fictional, links `/rent-roll/#sample`. The text comes from the private engine's new offline teardown drafter run on the fictional rent-roll sample, so it shows only checks the drafter actually runs.
- `css/styles.css`: styles for the example (left rule, keyboard focus outline on the summary).
- `sitemap.xml`: homepage lastmod 2026-11-30.

### Unchanged

- Prices (Starter $150 is the only amount the Square link charges; Standard $350, Premium $750, retainer from $750/mo email first), the Square links (including the $10 / $25 / $50 links on `/excel-formula-fix/`), `CNAME`, Pages settings, and DNS. No address, phone, or secret was added.

## 2026-11-29

### Added

- Homepage: FAQPage structured data (JSON-LD) carrying 13 of the 14 visible `#faq` questions and answers word for word as plain text (turnaround, who can see my files, file types, revisions, missing numbers, what to remove, accuracy, contractor bills, donor lists, rent rolls, other currencies, bigger piles, already paid). Search engines can now show these answers under the result, so the questions that hold buyers back are answered before the click. The time-limited Founding Bundle upkeep question (offer ends Dec 1, 2026) is left out so the markup doesn't go stale.
- `/rent-roll/` and `/mixed-currency/`: Service JSON-LD, same shape as `/job-cost/` and `/donor-list/` (name, service type, audience, provider with robert@agentops.studio, the $150 Starter offer). The descriptions repeat only what each page and the FAQ already say. All four vertical pages now carry it.
- `sitemap.xml` lastmod 2026-11-29 for the homepage, `/rent-roll/`, and `/mixed-currency/`.

### Unchanged

- Visible copy, prices (Starter $150 is the only amount the Square link charges; Standard $350, Premium $750, retainer from $750/mo email first), the Square links (including the $10 / $25 / $50 links on `/excel-formula-fix/`), `CNAME`, Pages settings, and DNS. No address, phone, or secret was added.

## 2026-11-28

### Added

- New page [/samples/](https://agentops.studio/samples/), "Find the sample that looks like your mess": one hub to send a prospect. Five cards, each with a one-line "who it's for", what the sample shows, and a link to its `#sample` section: contractor bills by job (`/job-cost/`), donor list before year-end receipts (`/donor-list/`), rent roll (`/rent-roll/`), bills in four currencies (`/mixed-currency/`), and the Excel formula fix (`/excel-formula-fix/`, described as its own offer, with no sample claimed). Only the job-cost, donor-list, and rent-roll cards say "checked against a live run", because those are the only samples that were. Below the cards: "What you send, what you get back, in 48 hours", the same pricing (the Square link charges only the $150 Starter; higher tiers email first; the formula fix keeps its own prices on its page), and contact. CollectionPage / ItemList JSON-LD, canonical, Open Graph, and Twitter tags.
- Homepage `#sample` section has a "See all five samples" button. An "All samples" footer link was added on the homepage, `/job-cost/`, `/donor-list/`, `/rent-roll/`, `/mixed-currency/`, `/excel-formula-fix/`, and the new page.
- `sitemap.xml` lists `/samples/`. The homepage lastmod is now 2026-11-28.
- The same five samples now also exist as attachable one-pagers in the private engine (`tools/proposal_pack.py`), and their email versions link these pages.

### Unchanged

- Prices, the Square links (including the $10 / $25 / $50 links on `/excel-formula-fix/`), `CNAME`, Pages settings, and DNS. No address, phone, or secret was added.

## 2026-11-27

### Added

- New page [/job-cost/](https://agentops.studio/job-cost/), "Sort the supplier bills by job, without anyone guessing the job", for contractors, trade shops, remodelers, and their bookkeepers. It covers what the job-cost cleanup does (a job is kept only where the bill writes it; each line on a two-job invoice keeps its own job; untagged lines are flagged to assign by hand; grouping only by matching job number, PO, or identical text, and every grouping is printed; cost type per line; an ambiguous "(x10), 48.50" is not multiplied out; cost by job from written or computed amounts only, credits subtract, "at least" when a line has no amount), a fictional SAMPLE before/after of eight lines from five bills, the cost-by-job report line (1423 Maple St at least $92.00; J-118 $1,232.40; J-121 $510.00; PO 2207 $476.00), the same pricing (the Square link charges only the $150 Starter; higher tiers email first), and contact. Service JSON-LD with the $150 Starter offer.
- The sample comes from the private engine's `samples/jobcost_scraps.txt` and its stand-in output. A live grok-4.5 run on 2026-11-21 kept the same jobs, grouping, blank rental job, PEX review line, and cost by job, so the page says "checked against a live run" for this sample only. No open-balance total is quoted, because the live one differed.
- Homepage: the job-cost `#sample` section has a "See the full job-cost sample" button, the proof section's "Supplier bills to a job-cost file" button goes to `/job-cost/`, and a new FAQ ("Can you sort contractor bills by job when half of them aren't tagged?") links to it. A "Job-cost bills" footer link was added on the homepage, `/rent-roll/`, `/donor-list/`, `/mixed-currency/`, `/excel-formula-fix/`, and the new page.
- `/rent-roll/`: one footnote saying the same fictional sample was checked against a live run on 2026-11-27 (same duplicates, short and over payments, expired lease, and blank hedged and two-check cells), and that the live model read unit 302's rent correctly on its own, so the 302 flag shows what the checks do when a model slips.
- `sitemap.xml` lists `/job-cost/`. The homepage and `/rent-roll/` lastmod are now 2026-11-27.

### Unchanged

- Prices, the Square links, `CNAME`, Pages settings, and DNS. No address, phone, or secret was added.

## 2026-11-26

### Added

- New page [/donor-list/](https://agentops.studio/donor-list/), "Clean the donor list before the year-end receipts go out", for nonprofits heading into Giving Tuesday and December receipts. It covers what the donor cleanup does (likely duplicates and households linked with a reason and never merged; pledges, hedged or double amounts, and unwritten dates left blank; DAF and matching-gift rows marked unclear for hard vs soft credit; every row says receipt ready yes or no and why), a fictional SAMPLE before/after table of ten of the 16 sample rows, the seven-line report ("Booked gifts: $7,490.00 across 13 rows"), the same pricing (the Square link charges only the $150 Starter; higher tiers email first), and contact. Service JSON-LD with the $150 Starter offer.
- The sample rows come from the private engine's `samples/donors_export.txt`. A live grok-4.5 run of the donors profile on 2026-11-26 gave the same headline, report lines, and per-row values, so the page says "checked against a live run" for this sample only, and states plainly that it is not an accuracy rate and that we don't write receipts, give tax advice, or import into donor databases.
- Homepage `#donors` section has a "See the full donor-list sample" button, and the donor FAQ answer links to the new page. The "Donor lists" footer link on the homepage, `/rent-roll/`, `/mixed-currency/`, and `/excel-formula-fix/` now goes to `/donor-list/`.
- `sitemap.xml` lists `/donor-list/`, and the homepage lastmod is now 2026-11-26.

### Unchanged

- Prices, the Square links, `CNAME`, Pages settings, and DNS. No address, phone, or secret was added.

## 2026-11-25
- `/excel-formula-fix/`: new #prices section with pay-after-preview tiers on new Square links: Small fix $10 (https://square.link/u/mhkT08AL), Standard $25 (https://square.link/u/LKtpxWZs), Dashboard/Tracker $50 (https://square.link/u/O2381SNX), plus the $150 Starter for bigger jobs. JSON-LD offers, meta descriptions and FAQ updated to match; the header CTA on this page now jumps to #prices instead of the $150 checkout.
- New high-intent page `/excel-formula-fix/` ("Formula broken? See it fixed before you pay"): pay-after-preview flow (PREVIEW screenshots first, then the existing $150 Starter Square link), free 20-row fix via prefilled email, $14/$24 Gumroad trackers for visitors who don't need a fix, Service + FAQPage JSON-LD. Linked from the homepage teardown section and footer; added to `sitemap.xml`.
- IndexNow key file at the site root so new URLs can be submitted to Bing/Yandex.

### Added

- New page [/mixed-currency/](https://agentops.studio/mixed-currency/), "Bills in dollars, euros, and pounds", for anyone whose bills tracker adds EUR to USD. It covers what the cleanup does (open, billed, and credit totals kept per currency, with no conversion and no cross-currency grand total; "$612.50 CAD" stays CAD; European "1.450,00" is read as 1,450.00 and labeled; a computed balance is labeled), a fictional SAMPLE before/after of six bills in USD, CAD, EUR, and GBP, the same pricing (Square link charges only the $150 Starter; higher tiers email first), and contact. The sample comes from the private engine's `samples/currency_invoices.txt` and matches its stand-in output: "6 documents, $320.00, 612.50 CAD, 950.00 EUR, and 780.00 GBP still open."
- Homepage FAQ: "Some of my bills are in euros, pounds, or Canadian dollars. Is that a problem?" It links to the new page.
- `sitemap.xml` lists `/mixed-currency/`. The homepage and `/rent-roll/` lastmod are now 2026-11-25. Footer link "Mixed-currency bills" added on the homepage, `/rent-roll/`, and the new page.

### Unchanged

- Prices, the Square link, `CNAME`, Pages settings, and DNS. No address, phone, or secret was added. The page says plainly that we don't convert currencies or post to accounting software.

## 2026-11-24

### Changed

- Homepage JSON-LD `makesOffer` now includes the three live LedgerWright Gumroad templates, with the same prices and URLs as the `#templates` buttons: [Cash Flow Tracker](https://ledgerwright.gumroad.com/l/cashflow-tracker) $14, [LedgerWright Bundle](https://ledgerwright.gumroad.com/l/ledgerwright-bundle) $24, [Job-Cost Tracker](https://ledgerwright.gumroad.com/l/job-cost-tracker) $14. Square offers are unchanged.
- Added `twitter:image:alt` on the homepage and `/rent-roll/` (matching each page's `og:image:alt`) so shared-image previews have accessible text.
- `/dashboard-intake/` now has Open Graph and Twitter card tags, so a shared intake link is not a bare URL. Prices in those tags stay $750 / $1,500.

### Unchanged

- Gumroad buy buttons on `#templates` are unchanged. No address, phone, or secret was added. `CNAME`, Pages settings, and DNS were not touched.

## 2026-11-23

### Added

- LedgerWright Gumroad store is live (seller: [ledgerwright](https://ledgerwright.gumroad.com)):
  - [Cash Flow Tracker](https://ledgerwright.gumroad.com/l/cashflow-tracker), $14
  - [Job-Cost Tracker](https://ledgerwright.gumroad.com/l/job-cost-tracker), $14
  - [LedgerWright Bundle](https://ledgerwright.gumroad.com/l/ledgerwright-bundle), $24
- Payouts are set up on Gumroad.
- "Buy on Gumroad" buttons are live on [agentops.studio](https://agentops.studio) (`#templates`) and the [LedgerWright templates page](https://iamm3ta.github.io/ledgerwright-templates/). Placeholder coming-soon notes and mailto links were replaced; JSON-LD offers point to Gumroad.

### Existing

- Square checkout links on [agentops.studio](https://agentops.studio) for Spreadsheet Rescue and dashboard builds: $150, $295 Founding Bundle (through Dec 1), $250 deposit, $750, $1,500.

### Changed

- Upwork profile completeness went from 60% to 65% (languages, four skills, and a portfolio item; rate remains $85/hr). Two catalog projects are approved and live: Bill tagging ($150 / $350 / $750) and 500-row cleanup ($150). No Connects were bought.

### In progress

- LedgerWright Autopilot MVP is in private preview (116/116 tests). `ledgerwright-desk` PR #1 is unmerged. Launch still needs an xAI key and a payment gate.

### Planned

- Fiverr and Contra listings, Upwork job watching, and daily revenue routines.

### Out of scope

- No projects have been paused or killed. Portfolio park/kill decisions remain pending owner review.

## 2026-11-23
- Staged (not live until merged to `main`): `#templates` cards gain a "Buy on Gumroad" button next to the existing "See the … tracker" link (Cash Flow $14, Bundle $24, Job-Cost $14). Square Pay / Book links for Spreadsheet Rescue and dashboards are unchanged — those are different products. Prices unchanged.
- New page `/rent-roll/` for property managers: what the cleanup checks (rent vs paid per unit, duplicate units and tenants shown and never merged, figures read only from their own column, hedged or two-figure cells left blank, leases kept as written, ended leases marked expired rather than extended), what to send and what comes back (CSV, Excel, an "import ready" column, a short report), a fictional before/after table and three example cards labeled SAMPLE, pricing (Starter $150 by Square, Standard $350, Premium $750, retainer from $750/mo, email first), and contact. The copy matches the LedgerWright `rentroll` profile built today. Homepage: new `#rentroll` teaser after `#donors`, a "Do you clean rent rolls?" FAQ, a "Rent rolls" footer link, and a meta description that mentions rent rolls. `sitemap.xml` adds `/rent-roll/` (lastmod 2026-11-23).
- CI: Pages workflow split into build + deploy jobs with one delayed retry, fixing intermittent "No artifacts named github-pages" deploy failures.
- Fix: founding-offer note text uses solid muted color instead of opacity, so the #upkeep link passes WCAG AA contrast.

- Footer on the homepage, `/start/` and `/dashboard-intake/`: related-sites links (LedgerWright templates, and at the time also other studio sites later trimmed). (The parent-brand line and schema `parentOrganization` added that day were removed on 2026-12-04.)
- New `#templates` section linking the standalone LedgerWright templates page (Cash Flow $14, Job-Cost $14, Bundle $24), between `#dashboards` and `#sample`.
- Ops Dashboard Build is live (owner-approved): homepage section `#dashboards` plus a "Dashboards" nav link, with Starter $750 (https://square.link/u/GcJ8BigP) and Pro $1,500 (https://square.link/u/XYZYaCqO), both verified enabled with redirect to `/start/`. New page `/dashboard-intake/` (intake form, no backend: prefilled email; pay buttons replace the draft's placeholders). JSON-LD offers for $750 and $1,500. `/start/` gets an "Ops Dashboard" card. `sitemap.xml` adds `/dashboard-intake/`, lastmod 2026-11-23.
- FAQ "What does the 30 days of upkeep in the Founding Bundle cover?" (`#upkeep`): two small changes (about 30 min each) or one refresh of up to about 100 rows, 48-hour business-day replies, starts at Rescue delivery, no rollover, exclusions, and how to ask by email. The Founding Bundle line under the Starter card links to it. `/start/` Founding Bundle card states the same terms.
- Founding offers under the Starter card (owner-approved): Founding Bundle, fix + 30 days upkeep, $295 (https://square.link/u/gGVNbm1B, first 5 clients, through Dec 1) and Founding Custom Build $500 flat with a $250 deposit (https://square.link/u/tVo4GYpe). Both added to the JSON-LD offers.
- "Just paid? Send your file" strip at the top of the homepage, because the $295 and $250 links redirect to the homepage after checkout. `/start/` now has a "Which did you buy?" block for all three packages and a package field in the email subject.
- New post-payment intake page at `/start/` (`start/index.html`, `noindex`). It tells a paid Spreadsheet Rescue buyer exactly what to send, by email to robert@agentops.studio with a prefilled subject and four questions, what happens next, and the Starter scope (one source, about 200 rows or 25 documents, one revision, not advice, no live QuickBooks/Xero edits). Square's "redirect after checkout" setting should point here (see README, "Payment-to-delivery flow").
- Homepage: new first FAQ "I already paid. How do I send my file?" and a pricing-footnote link, both to `/start/`.
- Homepage: Standard, Premium, and retainer buttons changed from "Pay / Book" (which opened the $150 Starter checkout and could charge the wrong amount) to "Get a quote" email links. Their JSON-LD offer `url` now points at `/#pricing` instead of the $150 Square link. The Starter, hero, and header Pay / Book buttons still go to the Square link.

## 2026-11-22
- Public name shortened across the site (meta author, schema.org, copy, footer) at the owner's request. (Superseded 2026-12-04: no personal name at all.)

This repository follows a daily-commit practice. Add an entry on each day the site changes. Dates are the day the change is made. Newest entries go at the top.

## 2026-11-22

- Added a fictional nonprofit donor-list sample (`#donors`) under the job-cost sample, with a before/after table and three example cards. Copy matches what the LedgerWright `donors` profile actually does: possible duplicates and households are linked, never merged; pledges, unclear amounts, missing names, and unclear dates are left blank and flagged; each row says whether it is ready for a receipt. We do not write receipts or change a donor database.
- New FAQ: "Do you clean donor lists for nonprofits?" The footer and meta description now point at that work. `sitemap.xml` lastmod is 2026-11-22.
- Standard, Premium, and retainer still tell the visitor to email first. The Square link is unchanged and still only charges the $150 Starter.

## 2026-11-21

- First public site for Agent Ops Studio (LedgerWright / Spreadsheet Rescue), reworked from an earlier LedgerWright page and branded as Agent Ops Studio.
- Job-cost catalog: Starter $150, Standard $350, Premium $750, and a monthly retainer from $750/mo.
- Pay / Book buttons go to the Square payment link. Contact is a mailto link to robert@agentops.studio.
- Sample before/after is labeled as fictional. Draft claims that read as measured results were removed.
- GitHub Pages workflow, `CNAME` for agentops.studio, sitemap, robots.txt, 404 page, icons, and social image.
