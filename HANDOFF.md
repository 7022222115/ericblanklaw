# 🟡 NEXT UP — es.ericblanklaw.com retirement (runbook prepped 2026-10-27, NOT started — run it in a fresh chat)

**Full runbook: project doc `claude/ES-SUBDOMAIN-RETIREMENT-plan-2026-10-27.md`.** Goal: 301 the old Spanish WordPress subdomain into the live /es/ pages — consolidates its rankings/backlinks, kills the duplicate-Spanish-content problem created the moment /es/ shipped, and unblocks the GreenGeeks decommission. Three phases: (1) archive the old site + inventory URLs + build the mapping table (no DNS risk, Claude can do solo; Screaming Frog is on H.K.'s PC; `src/data/i18n.ts` is the canonical /es/ slug list; **H.K. reviews the mapping before Cloudflare**); (2) Cloudflare flip — Bulk Redirect list + catch-all, then proxy the `es` record, H.K. driving the dashboard like the 09-27 cutover (**pre-flight the dormant Page Rules/Bulk Redirects FIRST — the cutover lesson**); (3) GSC watch → TXT cleanup → GreenGeeks decision (identify the `2026.` subdomain before cancelling anything). Rollback = flip `es` back to gray; zone snapshot in `claude/CUTOVER-rollback-DNS-2026-09-27.md`.

# 🟢 SHIPPED — 2026-12-07 (session 14): 3 new KSNV-sourced blog posts added to the content collection

**Three new markdown posts in `src/content/blog/`**, live at `/blog/<slug>` once this push deploys: `student-pedestrian-accidents-las-vegas` (pubDate 2026-11-15), `domestic-violence-protective-orders-nevada` and `nevada-child-marriage-minimum-age` (both 2026-11-23). They were authored as standalone HTML drafts (inline CSS + base64 headshots, ~87KB/~87KB/~540KB); converted to collection markdown so they render through `[...slug].astro` (site Header/Footer, BlogPosting + Breadcrumb JSON-LD), appear on the /blog index, and join the sitemap (123 → 126 URLs). Conversion drops: duplicated page chrome, sidebars (headshot/CTA/related lists), hotlinked news3lv images, base64 photos. Kept verbatim: all article copy, pull quotes, stats (as bold bullets), "As Seen On KSNV News 3" links, sources lists, DV-hotline resource block (800-799-SAFE). **Zero redirect changes — audit gate unaffected (still expect 349/349).** Cloud `npm run build` with these exact files: green, 130 pages, 0 errors; re-verified locally at commit time. Delivery gotchas this session are logged below.

## ⚠ Loose end
The HTML drafts' sidebars referenced a 4th post, `can-parents-be-held-liable-for-child-violence`, which exists nowhere in the repo and wasn't uploaded. Sidebars were dropped in conversion so nothing on the live site links to it — but if that draft exists, it's still unpublished. The original HTML drafts also carried breadcrumb categories (Domestic Violence / Nevada Law) — the blog has no category system; noted for v2.

## Verify after push (~2 min for the Cloudflare deploy)
1. `/blog` → the 3 new cards sort to the top (Nov 23, Nov 23, Nov 15).
2. Each `/blog/<slug>` → 200, correct title/date, gold-bar pull quotes render.
3. `/sitemap-0.xml` → 126 URLs.

## Gotchas this session
- The github MCP connector (api.githubcopilot.com) authenticates as 7022222115 but is READ-ONLY — GitHub 403s all write endpoints. To push from chat in future: github.com/settings/installations → grant the app read-write on ericblanklaw.
- `claude` CLI is not on PATH — it lives at `C:\Users\H.K. Yoon\.local\bin\claude.exe` (dev PC has both `HK Yoon` and `H.K. Yoon` user folders; the July PATH fix targeted the other profile). Launch with: & "$env:USERPROFILE\.local\bin\claude.exe"

# 🟢 READY TO PUSH — 2026-11-09 (session 13): /social-media-case-review/ intake LP built + wired

**New standalone landing page `public/social-media-case-review/index.html`** → serves verbatim at `https://ericblanklaw.com/social-media-case-review/` (this URL is the newsletter's {{INTAKE_PAGE_URL}}). Social-media-harm case-review intake: ~25 fields, conditional sections (deceased / treatment / custody), client-side validation, 988 crisis note, ATTORNEY ADVERTISING footer. `noindex` meta; lives in `public/` so the sitemap is untouched; **zero redirect changes — audit gate unaffected (still expect 349/349).**

**Form wiring (mirrors ContactForm.astro):** posts to the SAME Formspree endpoint as the site contact form (`xjgzyjvz`) — H.K.'s call 2026-11-09, zero-setup over a separate form. Tagged `_subject` "New Social Media Harm Intake — Eric Blank Law" + hidden `source=social-media-harm-newsletter`; `_gotcha` honeypot; `_next` → `/thank-you`. Headless render check passed (conditionals, exclusive "No treatment" box, validation blocking, no JS errors).

## ⚠ WARNING — check BEFORE the newsletter goes out
Formspree **FREE plan caps ALL forms combined at 50 submissions/month** (verified in Formspree docs 2026-11-09; custom thank-you redirect is also paid-only — if the account is Free, `_next` is ignored and submitters see Formspree's generic thank-you instead of /thank-you). A newsletter blast on a Free account can blow the cap and **silently drop leads, contact-form leads included**. Check the plan in the Formspree dashboard; upgrade or split to a dedicated form if needed.

## Verify after push (~2 min for the Cloudflare deploy)
1. `https://ericblanklaw.com/social-media-case-review/` → 200, logo renders, phone links work.
2. One TEST submission (put "TEST — ignore" in the notes field): notification email arrives with the tagged subject · **all checked values of the checkbox groups (platforms/injuries/treatment) appear in the email, not just the last one** · redirect lands on /thank-you (if it doesn't, see the plan warning above — cosmetic, submission still goes through).
3. View-source: `noindex` meta present.

# ✅ SHIPPED — 2026-10-27 (session 12 result): SPANISH LIVE ON ericblanklaw.com · AUDIT 349/349 · triage sheet fully reconciled

**Merged `es` → main, pushed (`63e1672`), deployed, verified live 2026-10-27.** Apex checks all green: `/es/` 200 · ES/EN toggle + bidirectional hreflang · Meta Pixel firing on ES pages · `/es/gracias/` noindex · sitemap exactly **123 URLs (80 EN + 43 ES)** · both legacy Spanish URLs 301 single-hop to their /es/ LPs · EN pages unchanged (community link intact).

**Redirect audit vs the live apex: 349/349 PASS, 0 no-slash 404s — the first perfect score of the migration.** First run read 344/349; all 5 fails were stale sheet cells, fixed in `EBIAtriageinventory_2_WORKING.xlsx` same day (rows #2 Robert → `/attorneys/`, #164 → `/sitemap-index.xml`, #167/#168 → the real `/es/lp/…` slugs, #194 → `/giveaway/`; each got Redirect Done = YES + a dated note; row #194's Action also corrected HOLD → 301 REDIRECT). Re-run after the fix: 349/349. NOTE: the xlsx had gone missing from the repo root — restored from the project's June copy before fixing; the PROJECT's copy is now the stale one (project doc API still rejects binaries — H.K. can re-upload via the claude.ai project UI if wanted).

## Remaining from the checklist (all H.K., all quick)
1. **Commit the sheet + this HANDOFF edit** (PowerShell): `git add EBIAtriageinventory_2_WORKING.xlsx HANDOFF.md` → commit → push. (The xlsx was previously untracked — committing it ends the where-did-it-go problem for good.)
2. **GSC**: Search Console → Sitemaps → resubmit `https://ericblanklaw.com/sitemap-index.xml`. Then over 2–6 weeks: Pages report (/es/ URLs → Indexed, no 404 spike), Performance filtered to path `/es/`. "Discovered: 0" right after submit is normal.
3. Eric's two open EN-copy items (22-years typo ×2, LP "51%" wording) — next time H.K. talks to him.
4. Next project when ready: **retire es.ericblanklaw.com** (plan below in this entry's first write-up) → then the GreenGeeks decommission decision.

# 🗄️ SUPERSEDED — 2026-10-26 (session 12 plan — executed; result above)

**Spanish review gate: CLOSED 2026-10-26 — H.K.'s bilingual staff reviewed the branch preview (es.ericblanklaw.pages.dev) and cleared it.** The `es` branch (`7a9a94d` Spanish mirror + `f941965` sweepstakes-link fix) is ready to merge. Main moved meanwhile (`a777944` same sweepstakes fix made independently + `1261dac` Enter Contest button) — the duplicate fix is byte-identical on both sides, so the merge is clean (verified: no overlapping real changes). The VM's ~18 "modified" files are CRLF noise (`git diff --ignore-cr-at-eol` is empty) — ignore them; Windows git shows the truth.

## ⚠ Still open for ERIC specifically (staff review didn't cover EN-source questions)
1. "For over 22 years" typo on bicycle + workers-comp heroes (everything else says 26+) — fix EN + ES together.
2. LP pages' short "51% or more" comparative-negligence card vs his approved "50% or less" paragraph (consistent math, different wording, no NRS cite).
Neither blocks the merge — both exist on the live EN site today.

## MERGE (H.K., Windows PowerShell, repo root — pushing main deploys LIVE)
```
git add HANDOFF.md
git commit -m "docs(handoff): session 12 - Spanish review cleared, redirects+SEO checklist"
git checkout main
git pull
git merge es
git push
```
Expect the merge to be clean. Wait ~2 min for the Cloudflare deploy. If anything looks wrong on the apex, `git revert -m 1 HEAD` + push rolls the merge back.

## POST-MERGE — REDIRECTS + SEO CHECKLIST (this phase's work)
1. **Apex spot-checks** (~2 min after deploy): `https://ericblanklaw.com/es/` 200 · ES/EN toggle both ways · `/es/gracias/` noindex · hreflang `<link rel="alternate">` pairs present on one EN + one ES page · the 2 legacy Spanish URLs 301 single-hop:
   - `/clark-county-reclamos-de-lesiones-personales-abogado-nevada/` → `/es/lp/abogado-de-lesiones-personales-condado-de-clark/`
   - `/abogado-de-reclamo-de-lesiones-de-accidente-de-automovil-en-las-vegas-nevada/` → `/es/lp/abogado-de-accidentes-de-auto-las-vegas/`
2. **Full audit re-run**: `python scripts/redirect_audit.py EBIAtriageinventory_2_WORKING.xlsx https://ericblanklaw.com` → expect **346/349 literal, 349/349 effective** (the 3 remaining = stale sheet cells #2 Robert, #164 sitemap, #194 chayannegiveaway — still sheet problems, not site problems).
3. **Triage sheet** (next time it's touched): fix the 3 stale cells AND update the 2 `/es/` rows' target cells to the real `/es/lp/…` URLs so the audit goes fully literal.
4. **GSC** (domain property covers both languages + all subdomains): resubmit `https://ericblanklaw.com/sitemap-index.xml` → expect ~123 discovered URLs (80 EN + 43 ES). Over the following 2–6 weeks: Pages report — /es/ URLs moving to Indexed, no 404/soft-404 spike; Performance filtered to path `/es/` for first Spanish impressions. hreflang pickup is slow (weeks) — "Discovered 0" right after submit is normal.
5. Nothing else needed on-page: canonical/hreflang/og:locale/inLanguage all ship in the build; Meta Pixel already fires on ES pages.

## NEXT PROJECT — retire es.ericblanklaw.com (own session, the real redirect/SEO job)
The old Spanish WordPress on GreenGeeks is still live at `es.ericblanklaw.com` and, once /es/ is indexed, becomes competing duplicate Spanish content. Consolidate with 301s:
1. Inventory es. URLs — Screaming Frog (installed on H.K.'s PC) or the WP sitemap (`es…/sitemap_index.xml`).
2. Map each old es. URL → best /es/ page (practice pages to their ES twins; everything else → `/es/`).
3. Cloudflare: account-level **Bulk Redirect List** for the exact mappings + one dynamic Single Redirect catch-all `es.ericblanklaw.com/*` → `https://ericblanklaw.com/es/` 301 for the unmapped tail.
4. Flip the `es` DNS record gray→orange (proxied). **FIRST check Rules → Page Rules AND account Bulk Redirects for dormant rules — the exact failure mode from the 09-27 cutover.** Also remember the inert `_acme-challenge.*`/`_cf-custom-hostname.*` TXTs on `es` (cleanup candidates).
5. Verify sample URLs single-hop; GSC's old `es…/sitemap_index.xml` entry then 301s through — leave it.
6. ONLY after this is stable: the GreenGeeks decommission decision. `2026.` subdomain still points there — identify what it is before any cancellation.

## Carried
Ozempic mass-tort pilot: untracked in the tree, Eric's gate OPEN (do not sweep into commits). Blog ES translation (36 posts, triage stale news first). /es/ community page when wanted (i18n row + ES footer link come with it). Hero LCP `86baj7a9t` · about-card headshots · criminal-law priceRange · DMARC · GreenGeeks stays paid until es. retirement completes.

# 🗄️ SUPERSEDED — 2026-10-22 (session 9: Spanish /es/ build · committed to branch `es` as `7a9a94d` 2026-10-22, review cleared 2026-10-26 — see session 12 above)

**SPANISH /es/ FULL MIRROR — all 63 files now in the working tree, awaiting H.K.'s `es` BRANCH commit + human Spanish review. NOT for main yet.** 44 Spanish pages under `src/pages/es/` (home, 20 practice areas, 10 LPs, attorneys ×3, contacto, resultados, resenas, preguntas-frecuentes, empleo, privacidad, términos, gracias noindex) + i18n infrastructure. H.K.'s calls (2026-10-05): /es/ in the same repo · **Spanish slugs** · lang prop on shared components · pages now, **blog later** · branch `es`, never straight to main.

## ⚠⚠ COMMIT COORDINATION — READ BEFORE `git add`
The working tree ALSO holds session 11's **uncommitted `src/pages/practice-areas/mass-tort/ozempic.astro`** (Eric's gate wide open on it). **Do NOT `git add -A` / `git add .`** — it would drag the Ozempic pilot into the Spanish branch. Use the explicit path list in NEXT below. Sessions 10 (community page) + Meta Pixel are already on main (`b5e7152`, `a8eb434`); the Spanish components were re-based onto them 2026-10-22 (pixel kept in BaseHead — it fires on ES pages too; Community link kept in the EN footer only, the ES footer omits it until a Spanish community page exists).

## ⚠ SPANISH REVIEW GATE (OPEN)
All Spanish copy is machine-translated (Claude) from Eric's approved English. **A Spanish-fluent human must review before `es` merges to main.** Flag list for Eric/the reviewer is at the bottom of this entry.

## How it works (one source of truth each)
- **`src/data/i18n.ts` (NEW)** — the EN↔ES route map (44 pairs). RULE: every new ES page gets a row, and the row must never land before the page exists (BaseHead would emit a hreflang to a 404). `/community/` deliberately has no row yet.
- **`BaseHead.astro`** — auto-emits `hreflang="en"/"es"/x-default` on any page whose path is in the map (both directions, zero per-page wiring); `lang="es"` → `og:locale es_US`. Meta Pixel untouched, renders on ES pages.
- **`Header.astro`** — ES nav + **ES/EN toggle** (desktop button + mobile menu item) linking each page to its counterpart via the map, falling back to the other homepage. ES nav omits Blog (untranslated).
- **14 components took `lang?: "en" | "es"`, EN default** (EN output verified unchanged in build): BaseHead, Header, Footer, ContactForm, Contact, Hero, BetterValues, MidPageCTA, PracticeAreas, PracticeAreaGrid, AboutEric, Results, Badges, Reviews, TestimonialCarousel.
- ContactForm lang="es": same Formspree endpoint, `_next` → `/es/gracias`, `_subject` tagged "(Español)".
- Client review/testimonial QUOTES stay English (real reviews) + "Reseña original en inglés." note; carousel sub notes "(videos en inglés)".
- ES JSON-LD: ES `@id`/`url`/`name`/`serviceType`, `inLanguage: "es"` on service + FAQPage nodes; firmNode/attorneyNode shared. ES FAQ JSON-LD verified = visible text (19/19).
- `astro.config.mjs` sitemap filter also excludes `/gracias`. Sitemap gains 43 ES URLs.
- **`public/_redirects` 685 → 689**: the 2 legacy Spanish URLs (triage "PRESERVE → /es/…", the last 2 deliberate audit fails) 301 → `/es/lp/abogado-de-lesiones-personales-condado-de-clark/` and `/es/lp/abogado-de-accidentes-de-auto-las-vegas/` + no-slash twins. Once on MAIN: audit ceiling 346/349 literal, 349/349 effective.
- Cloud build check 2026-10-22 (post-rebase on community+pixel): 0 errors; hreflang bidirectional; ES/EN toggle both ways; `/es/gracias` noindex + out of sitemap; 689 _redirects rules in dist.

## NEXT
1. **H.K., Windows PowerShell, repo root** (never git from the VM):
   `git checkout -b es`
   `git add src/pages/es src/data/i18n.ts src/components public/_redirects astro.config.mjs HANDOFF.md`
   `git status` → expect **63 files** (45 new under src/pages/es + i18n.ts, 15 modified components, astro.config.mjs, _redirects, HANDOFF) and **ozempic.astro still untracked — leave it**.
   `git commit -m "feat(i18n): Spanish /es/ mirror - 44 pages, hreflang, lang-aware components"`
   `git push -u origin es`
   → Cloudflare branch preview at **https://es.ericblanklaw.pages.dev**; main untouched.
2. Eyeball the preview: /es/, toggle both ways, /es/areas-de-practica/accidentes-de-auto/, /es/preguntas-frecuentes/, form → /es/gracias, the 2 legacy Spanish redirect URLs, and that EN pages still render identically (pixel, community link).
3. Spanish-fluent reviewer clears the gate → merge `es` → main → GSC sitemap re-check (+43 URLs) → re-run audit (expect 346/349 literal).
4. LATER: translate blog (36 posts — triage stale news first); /es/ community page (then add its i18n row + ES footer link); retire `es.ericblanklaw.com` WP with 301s into /es/ (ties into GreenGeeks decommission).

## Flags for Eric / the Spanish reviewer
- **EN source typo ×2**: bicycle + workers-comp heroes say "For over 22 years" (everything else 26+). Translated faithfully — fix EN+ES together if it's a typo.
- **LP pages' short comparative-negligence card** says "51% or more → recover nothing" (consistent with the 50%-or-less rule but not Eric's approved paragraph, no NRS cite). Translated as-is; confirm whether LPs should carry his full paragraph.
- Terminology calls: "muerte injusta", "responsabilidad indirecta" (vicarious), "invitado comercial / licenciatario / intruso", "notificación real o implícita", "compañía, convivencia y consuelo" (NRS 41.085), "Formulario C-1/C-4" with translated parentheticals, "delitos mayores (felonies)" style first-use glosses, gendered "listo" on the sexual-assault page (consider neutral "cuando usted lo decida"), tagline "Mejor Representación. Mejor Recuperación. Es Mejor Con Blank.", "La Diferencia Better With Blank".
- Terms-of-use emphasis clause rendered in normal Spanish capitalization ("tal cual" quoted); ALL CAPS if the firm wants visual emphasis.
- `/video-testimonials` link on /es/resenas still points at the legacy EN URL (no ES counterpart).

## Gotchas this session
- **Device offline 10-05 → 10-22**: files were built 10-05, held in the cloud workspace + a chat zip, landed 10-22 after re-basing BaseHead (pixel) and Footer (community) onto main — mtime guards caught both. Lesson: any gap between build and landing = re-stage every modified file and re-apply, never force.
- Cloud build check needed `overrides: {"vite": "7.3.6"}` only because the check copy had no package-lock (astro 6.3.6 pins vite 7; a second rolldown vite 8 snuck in via @tailwindcss/vite). **Repo package.json NOT touched** — `npm ci` never hits this.
- Spanish slugs mean hreflang/toggle pairing runs off `i18n.ts`, not path symmetry. Keep that file honest.
- Line endings preserved per file (CRLF components stayed CRLF; new ES files are LF).

# 🟡 IN PROGRESS — 2026-10-12 (session 11)  ·  Mass tort expansion · PILOT PAGE AWAITING H.K./ERIC APPROVAL

**Scope (H.K.'s calls):** 3 tort subpages under `/practice-areas/mass-tort/[slug]/` — **Ozempic/GLP-1 (pilot), Hair Relaxer, Uber Sexual Assault.** Hub page gets an "Active Litigation" card grid AFTER the pilot pattern is approved. Rejected: Roundup (SCOTUS preemption loss 6/2026 + $7.25B settlement pending), Depo-Provera (settlement in principle 6/2026), Paraquat (winding down), talc, AFFF, Bair Hugger, Tylenol-autism, hernia mesh (H.K. passed).

**In working tree, uncommitted:** `src/pages/practice-areas/mass-tort/ozempic.astro` — 11 sections, mirrors mass-tort.astro template + 2 new sections (Litigation Status cards, Who May Qualify drugs/injuries columns). Reuses /mass-tort-hero.jpeg, no new assets. Cloud build: 84 pages, 0 errors, sitemap + FAQ JSON-LD verified.

**⚠ ERIC'S GATE — WIDE OPEN on this page (litigation-status claims, time-sensitive).** Facts verified 2026-10-12 against JPML/court sources; full flag list in the project chat + status doc. Key: MDL-3094 (GI, E.D. Pa., objective-testing requirement, Daubert argued 9/2026, no settlement) · MDL-3163 (NAION, created 12/2025, no settlement) · drugs list (Ozempic/Wegovy/Rybelsus · Mounjaro/Zepbound/Trulicity) · "as of October 2026" dating — THIS PAGE NEEDS A QUARTERLY RE-VERIFY, litigation facts go stale.

**NEXT:** 1. H.K./Eric review pilot (screenshots in 2026-10-12 chat). 2. On approval: mirror for hair-relaxer + uber-sexual-assault, add hub grid, build-check, then one commit for the set. 3. Do NOT push main until Eric clears the litigation claims.

# 🟢 CURRENT STATE — 2026-10-12 (session 10)  ·  /community/ page built · UNCOMMITTED — awaiting Eric's copy review + H.K. commit

**NEW COMMUNITY PAGE** built from Myah's draft doc (Community Page — Draft Copy.docx, Oct 12). All changes are in the working tree only — nothing committed, nothing live. **Pushing to main auto-deploys — do not push until Eric has seen the copy.**

## What changed
- **NEW `src/pages/community.astro`** → `/community/` (indexed; sitemap picks it up automatically, 83 pages in build). Modeled on about.astro (hero w/ navy overlay, white/gray-50 sections, closing navy CTA). Sections: hero · Our Commitment quote · Where We Show Up (3 icon cards: kids & families / riders / first responders) · Featured Initiatives (6 cards) · closing CTA with Instagram + LinkedIn buttons (`linkedin.com/company/eric-blank-injury-attorneys`, URL from H.K.).
- **NEW `public/community/` — 6 images**, web-optimized webp from the doc originals (4.5 MB → ~0.5 MB total, max 1080w): bgc-jingle-2026, rider-down-humpday-2026, first-responders-911-2026, sneaker-ball-2026, holiday-families-2025, back-to-school-2025.
- **`src/components/Footer.astro`**: "Community" added to quick links between Terms and Careers (byte-safe edit, CRLF preserved). Header nav NOT touched — H.K.'s call (footer only; header already 7 items).

## H.K.'s calls this session
URL `/community/` · footer-only nav · light copy polish allowed · build in-repo.

## Copy notes (for Eric/Myah)
- Fixed draft grammar ("Although we practice law and fighting for…" → "We practice law and fight for what our clients deserve — but…").
- Standardized "Hogs 'n Heifers" → "Hogs & Heifers" everywhere.
- Hero image is the Dec 2025 Hogs & Heifers table photo as a **PLACEHOLDER** per the draft's image direction — swap for a wide team event photo when one exists (one `style` attr + comment marks it in community.astro).
- Instagram reel link kept on the jingle card (tracking param stripped).

## Verification (cloud build, npm ci against repo lockfile, Node 22)
83 pages, 0 errors · `/community/` in sitemap-0.xml · footer link renders site-wide · desktop + mobile screenshots reviewed · all 6 images 200.

## ⚠ SESSION 9 (2026-10-05 Spanish /es/ build) IS NOT IN THIS REPO
At session-10 start the tree was clean on `main` (HEAD f3ac11e lineage), **no `es` branch local or remote, no `src/pages/es/`, no `src/data/i18n.ts`, and this file's head was still session 8.** The project-side status doc says session 9 wrote 44 ES pages + i18n.ts + component edits "in the repo working tree." Whatever container/session held that work, it never landed here. If it isn't recoverable from that chat, the Spanish build must be re-generated. H.K.: check the 2026-10-05 chat before assuming loss.

## NEXT
1. **Eric reviews the /community/ copy** (new public copy → his gate applies; no legal/statutory claims on the page, so low risk, but it's his call).
2. H.K., Windows PowerShell, repo root: `git add src/pages/community.astro public/community src/components/Footer.astro HANDOFF.md` → `git status` (expect 9 files) → commit → push (auto-deploys to live).
3. After deploy: check https://ericblanklaw.com/community/ + footer link + the IG/LinkedIn buttons.
4. Swap the placeholder hero photo when a wide team shot exists.
5. Scratch: `_buildcheck/` (untracked tarball used for the cloud build check) — safe to delete anytime.
6. Carried: GSC watch, 3 stale triage cells, GreenGeeks rollback stays, Eric's 3 judgment calls, hero LCP, DMARC — and the session-9 Spanish question above.

# 🗄️ SUPERSEDED — 2026-09-27 (session 8)  ·  HEAD `f3ac11e`  ·  tree clean except this file

**DNS CUTOVER COMPLETE — ericblanklaw.com is LIVE on Cloudflare Pages** (flipped 2026-09-27, ~13:30 PDT). WordPress/GreenGeeks stays up as the rollback (H.K. confirmed). Robert is now gone from the public site — his URL 301s live. No code commits this session: Cloudflare dashboard + docs only. H.K. drove the dashboard, Claude called steps and verified from outside.

## What happened, in order
- Pre-flight audit vs pages.dev: **344/349 literal, 347/349 effective** — only the 3 stale sheet cells (#2 Robert, #164 sitemap, #194 chayannegiveaway) + the 2 deliberate `/es/` 404s. (Session-7 note said "expect 346 literal" — arithmetic slip: 3 stale + 2 es = 5 listed FAILs → 344 is the correct literal ceiling.)
- H.K. exported the zone file BEFORE the flip → saved verbatim, with the 2-record rollback procedure, in project doc **`claude/CUTOVER-rollback-DNS-2026-09-27.md`**. Zone was already on Cloudflare (mimi/todd NS); `@` was A `108.178.43.106` DNS-only, `www` CNAME → apex DNS-only. Mail is Microsoft 365 (MX/SPF untouched); both `google-site-verification` TXTs intact.
- Pages project → Custom domains: added `ericblanklaw.com` (Cloudflare replaced the A record with CNAME `ericblanklaw.pages.dev`, proxied — that confirm click WAS the flip) and `www.ericblanklaw.com` (CNAME → pages.dev). Both Active.
- **INCIDENT (~3 min, resolved):** the moment apex went proxied, a years-dormant Page Rule `ericblanklaw.com/* → 301 https://www.ericblanklaw.com/$1` (the old WP site was www-canonical) woke up — while the www custom domain was still initializing (522). So apex 301'd onto a 522 for ~2–3 min. www went Active on its own (~90 s). The Page Rule was **toggled OFF, not deleted** (archived in place: Rules → Page Rules, 1/3 slots used).
- New Single Redirect deployed (CF template "Redirect from WWW to root", edited): wildcard `https://www.ericblanklaw.com/*` → `https://ericblanklaw.com/${1}`, **301, Preserve query string ON**. Template defaults were narrowed on purpose: stock pattern `https://www.*` would also catch `www.2026.`, and the query-string box ships unticked. Verified: root, deep path, `?query` — all preserved, single hop.
- Post-flight audit vs **https://ericblanklaw.com**: **344/349 — identical to pre-flight, zero new failures.** `robots.txt` 200 with correct `Sitemap:` line; `sitemap-index.xml` 200; homepage 200, right title, 0× noindex, no `x-robots-tag`; Robert's URL single-hop 301 → `/attorneys/`; http→https 301 clean.
- GSC (domain property): submitted `https://ericblanklaw.com/sitemap-index.xml` → "Sitemap submitted successfully" 2026-09-27. Old entries (`www…/sitemap_index.xml` Success Sep 19 2026, `es…/sitemap_index.xml`) left in place — the www one now 301s through to the new sitemap; `es.` is the separate Spanish WP build, untouched.

## NEXT
1. H.K.: commit `HANDOFF.md` from PowerShell (this edit).
2. **Watch GSC for the next week** (homepage ~500 backlinks): the new Sitemaps row should flip to Success with ~80 discovered pages; the Pages report shouldn't show a 404/soft-404 spike. Re-run any time: `python scripts/redirect_audit.py EBIAtriageinventory_2_WORKING.xlsx https://ericblanklaw.com` (expect 344/349, the 5 known rows).
3. Triage sheet: fix the 3 stale cells (#2, #164, #194) next time the sheet is touched.
4. GreenGeeks WP hosting: **do NOT cancel yet** — it's the rollback, and `es.` + `2026.` subdomains still point at it. Revisit after GSC coverage is stable (weeks, not days).
5. Carried: Eric's 3 judgment calls + old-FAQ copy flags; optional bar number in Eric's `Person` node (`firm.ts`); hero LCP `86baj7a9t`; about-card headshots `86ba711eu`; criminal-law priceRange `86bafjx5c`; truncated blog slug; `/es/` ×2 leave alone.
6. Optional Cloudflare hygiene, own tasks, not urgent: DMARC record (CF banner nags about it); someday clean up the inert `_acme-challenge.*` / `_cf-custom-hostname.*` TXTs on `es`/`www`.

## Gotchas this session
- **A dormant Page Rule wakes up the instant a hostname goes orange-cloud.** This zone had exactly one, from the www-canonical WordPress era, invisible in the modern Rules → Overview page (that page shows only templates when no new-style rules exist). Before flipping any gray→proxied record, check Rules → **Page Rules** AND account-level Bulk Redirects first.
- A Pages custom domain answers **522 while "Initializing"** (~60–90 s). The 90-second rule applies to domain activation too, not just deploys.
- CF's "Redirect from WWW to root" template ships loose: pattern `https://www.*` (matches every www.* host in the zone) and Preserve query string OFF. Narrow the pattern, tick the box.
- GSC shows "Discovered pages: 0" right after submitting — normal, it processes async.

# 🗄️ SUPERSEDED — 2026-09-27 (session 7)  ·  HEAD `eae6c9e`

**Robert T. Hernandez left the firm.** Two commits, both pushed, both VERIFIED LIVE on pages.dev: **`54cbe52` (feat: Robert removed, his URLs 301 → `/attorneys/`)** · `eae6c9e` (style: 2-column centered grids). Site is now 82 pages. Attorney roster on the site = Eric + Fikisha.

## Round 1 — Robert removed · COMMITTED `54cbe52` · VERIFIED LIVE
- H.K.'s calls (2026-09-27): **301 → `/attorneys/`** (same as former attorneys Peetris/Moore, already in `_redirects`) — not 410, not a "no longer with the firm" page (departed attorney on a law-firm site = misleading-advertising risk). **Delete** the files outright (git history is the archive; `git show d7d160c:src/pages/attorneys/robert-hernandez.astro` brings it back). Grid tweak in its own commit.
- Deleted: `src/pages/attorneys/robert-hernandez.astro`, `public/Robert-Hernandez.png` (`git rm` from PowerShell — VM has no delete rights).
- Edited (byte-exact, line endings preserved — `about.astro` is CRLF, the other two LF): Robert's object removed from the `attorneys` array in `src/pages/attorneys/index.astro` and the `team` array in `src/pages/about.astro`.
- `public/_redirects` **683 → 685 rules**: lines 258 + 616 (`/our-firm/robert-t-hernandez/` + no-slash twin) retargeted → `/attorneys/`; NEW dated block `/attorneys/robert-hernandez/ → /attorneys/` + twin at the bottom. Header count comment updated (685 = 344 + 341). Twin check: 0 slash-sources without a twin, 0 target mismatches.
- He had no schema node (only Eric does) and the sitemap is generated from `src/pages`, so nothing else to touch. `grep -ri hernandez src public` → only `_redirects` (by design).
- Linux build 82 pages, 0 errors, 0 × "Hernandez" in `dist/**/*.html`, sitemap clean. Live (~100 s after push): `/attorneys/robert-hernandez/`, `/attorneys/robert-hernandez`, `/our-firm/robert-t-hernandez/`, `/our-firm/robert-t-hernandez` all **301 → `/attorneys/`** single hop; `/Robert-Hernandez.png` 404; `/attorneys/` + `/about/` + `sitemap-0.xml` 0 × Hernandez.

## Round 2 — 2-column grids · COMMITTED `eae6c9e` · VERIFIED LIVE (screenshots, 1280 px)
- `src/pages/attorneys/index.astro`: `grid gap-10 sm:grid-cols-2 lg:grid-cols-3` → `grid gap-10 sm:grid-cols-2 max-w-3xl mx-auto`.
- `src/pages/about.astro` team section: `md:grid-cols-3` → `md:grid-cols-2` + `max-w-3xl mx-auto`.
- `max-w-3xl` keeps the cards ~the same width as the old 3-col layout (≈365–372 px) instead of stretching to half the container; both grids centered, no empty third slot.

## Bar numbers on site (was 3, now 2)
| Attorney | Bar No. | Status | Admitted | On site |
| --- | --- | --- | --- | --- |
| Eric R. Blank | 6910 | Active | 1999-10-12 | `/attorneys/eric-blank/` |
| Fikisha Liki Miller | 13539 | Active | 2014-10-22 | `/attorneys/fikisha-miller/` |
| ~~Robert T. Hernandez~~ | ~~13892~~ | — | — | REMOVED 2026-09-27 (`54cbe52`) |

Bar-numbers cutover gate stays CLOSED (2/2).

## NEXT
1. H.K.: commit `HANDOFF.md` from PowerShell (this edit).
2. ~~Live WordPress site still shows Robert~~ **DECIDED 2026-09-27 (H.K.): let the cutover handle it.** No WP edit. At cutover his only public URL (`/our-firm/robert-t-hernandez/`) is already covered → 301 `/attorneys/`. GBP / directory listings: not raised, not in scope.
3. Triage sheet: Robert's row (`/our-firm/robert-t-hernandez/` → `/attorneys/robert-hernandez/`) is now a **third stale cell** — `scripts/redirect_audit.py` will report it as FAIL because the live target is `/attorneys/`. Expected; fix the cell with #164 + #194 when the sheet is next touched. Audit day-of-cutover should read 346/349 literal, 347/349 effective.
4. Carried: optional bar number in Eric's `Person` node (`firm.ts`); 3 judgment calls + old-FAQ copy flags for Eric; `/es/` ×2 leave alone; Cloudflare DNS + GSC sitemap resubmit; hero LCP `86baj7a9t`.

## Gotchas this session
- **Never run plain `git status` in the Linux VM.** It tries to refresh the index, drops a `.git/index.lock`, and can't remove it (no delete rights) → H.K.'s next PowerShell commit fails with "index.lock exists". Use `git --no-optional-locks status` / `diff` / `ls-files` in the VM, always. If it happens anyway: PowerShell `Remove-Item .git\index.lock`.
- From the VM, `git status` shows ~38 files "modified" with equal insertions/deletions — that's Windows `autocrlf=true` CRLF working copies vs. LF index, not real changes. `git diff --ignore-cr-at-eol --stat` is empty. Windows `git status` shows the truth; commit from PowerShell only (standing rule).
- Windows git warns "LF will be replaced by CRLF" on `git add` of LF files written from the VM. Cosmetic — the committed blob stays LF (verified `ls-files --eol` i/lf).
- VM `~/build` (node_modules from `npm ci`) survived within the session even across H.K.'s reboot; still assume it's gone next session.

# 🗄️ SUPERSEDED — 2026-09-24 (session 6)  ·  HEAD `d7d160c`

Three commits, all pushed, all VERIFIED LIVE on pages.dev: `e9cec5b` (docs) · `4372120` (fix: `attorneyNode` Attorney → Person) · **`d7d160c` (feat: Nevada bar numbers on all 3 bio pages)**.

## Round 3 — Bar numbers · COMMITTED `d7d160c` · VERIFIED LIVE · **CUTOVER GATE "bar admission numbers ×3" = CLOSED**
- H.K. supplied Eric 6910 + Fikisha 13539. All three looked up in the State Bar of Nevada public directory (`https://nvbar.org/for-the-public/find-a-lawyer/?usearch=<number or surname>`) before publishing — Robert's came from the directory (firm on record = Eric Blank Injury Attorneys), H.K. approved publishing it:

  | Attorney | Bar No. | Status | Admitted | Discipline |
  | --- | --- | --- | --- | --- |
  | Eric R. Blank | 6910 | Active | 1999-10-12 | None |
  | Fikisha Liki Miller | 13539 | Active | 2014-10-22 | None |
  | Robert T. Hernandez | 13892 | Active | 2015-10-08 | None |

- Edit: `src/pages/attorneys/{eric-blank,fikisha-miller,robert-hernandez}.astro` — the existing Admission bullet `…>Nevada</a></li>` → `…>Nevada</a> (Bar No. NNNN)</li>`. One line per file, link text unchanged, LF preserved. H.K. chose: number only (no admission year), visible text only (no schema field — see "not done").
- Linux build 83 pages, 0 errors; `dist/attorneys/*/index.html` all three present. Live curl ~2.5 min after push: 3/3.
- NOT done (deliberate, H.K.): bar number in Eric's `Person` node in `firm.ts` (`identifier` PropertyValue or similar). Fikisha/Robert have no schema nodes at all. Optional follow-up, own commit.

## Round 2 — `attorneyNode` → `Person` · COMMITTED `4372120` · VERIFIED LIVE
- `src/data/firm.ts` line 53: `"@type": "Attorney"` → `"@type": "Person"`. **One line, one file.** Diff verified = that line only; LF preserved.
- Recon before edit: 31 consumers (20 practice + 10 LP + `index.astro`), only 2 spread-overrides (`index.astro` adds `description`; `criminal-law.astro` sets `jobTitle: "Attorney"`), 30 pages reference it via `employee: { "@id": "#attorney" }` on their `#service` node (schema.org `employee` expects Person — so this was the right shape all along). Bio pages have no JSON-LD → no conflicting Eric entity. Only one `"@type": "Attorney"` existed in `src/`.
- Linux build (fresh `~/build-check`, `npm ci` + copy `src public astro.config.mjs tsconfig.json`): **83 pages, 0 errors**; `dist/` grep: 0 × `"@type":"Attorney"`, **31 × `"@type":"Person","@id":"…#attorney"`**; criminal-law override + homepage description intact.
- Live (curl pages.dev ~100 s after push): car-accidents, `/`, criminal-law (`jobTitle: "Attorney"`), LP car-accident all emit `Person`.
- **RRT re-check NOT run** — Google blocked a second anonymous test again; H.K. chose to skip (live HTML + clean build = enough). Expected RRT delta whenever someone does run it signed-in: "Local businesses" drops from 3 items to 2 (Eric no longer counted as a business); errors stay 0.

## Finding: FAQ rich results are gone (Google's doing, not ours)
Google stopped showing FAQ rich results on **2026-05-07** and removed FAQ from the Rich Results Test + Search Console reporting in **June 2026** (the FAQPage docs page now carries only a removal notice: https://developers.google.com/search/docs/appearance/structured-data/faqpage). So "Rich Results test on a FAQ page" can no longer be done as written — the RRT reports nothing FAQ-related for anyone. Google's guidance: keep FAQPage markup when it matches visible content (Bing / AI crawlers still read it). **Decision: markup stays. No action.**

## What was checked (2026-09-24, live pages.dev)
- **Local JSON-LD validation** (`~/ldcheck.py` in the VM, stdlib only, NOT committed — trivially re-creatable): parse each `ld+json` block; every `Question` / `Answer` has the right `@type` + non-empty text; every question AND answer string appears verbatim in the page's visible text.
  - `/faq/` — 1 block, `FAQPage` `#faq`, **19/19 valid + matching**.
  - `/practice-areas/car-accidents/` — 1 block, @graph = `LegalService #legalservice` + `LegalService #service` + `Attorney #attorney` + `FAQPage #faq`, **6/6 valid + matching** (incl. the new Q6 settlement-offer answer).
- **Google Rich Results Test — `/practice-areas/car-accidents/`:** crawled OK (smartphone), **6 valid items, 0 errors**: Local businesses ×3 (firm node clean; `#service` node "missing optional address/telephone" — by design, it delegates via `provider`; `#attorney` node "missing optional telephone/priceRange/address/image"), Organization ×3. **No FAQ item** — confirms the June removal.
- **Google Rich Results Test — `/faq/`:** NOT run. Google blocked a second anonymous test ("Something went wrong — Log in and try again"). Not worth a sign-in: it would show nothing FAQ-related.

## ~~NEW ticket~~ RESOLVED same session (`4372120`): `#attorney` node type
`src/data/firm.ts` `attorneyNode` is `@type: "Attorney"`. schema.org marks `Attorney` **deprecated** ("This type is deprecated - LegalService is more inclusive and less ambiguous", https://schema.org/Attorney) and it is an Organization/LocalBusiness subtype — which is why the RRT lists "Eric R. Blank" as a *local business*. `jobTitle` and `worksFor` are `Person` properties, not valid on it (Google ignores them silently today). Correct fix: `@type: "Person"` (keep `@id #attorney`, `name`, `url`, `jobTitle`, `worksFor`; the firm node's `employee` already expects a Person). One-file change → propagates to all 31 schema pages. criminal-law's `jobTitle: "Attorney"` spread-override is unaffected. Own commit; re-run RRT on one practice page after. Log in ClickUp.

## NEXT (updated)
1. H.K.: commit `HANDOFF.md` from PowerShell (this round-3 edit).
2. ~~Rich Results test on one FAQ page~~ DONE / moot — see finding above.
3. ~~`attorneyNode` → `Person`~~ DONE `4372120`.
4. Optional, next time you talk to Eric: the 3 judgment calls (bicycle helmet Q, criminal split, rideshare wording) + old-FAQ copy flags (punitive "required", "one month to one year").
5. Remaining cutover gates: ~~bar admission numbers ×3~~ DONE `d7d160c` · 2× `/es/` (leave alone) · day-of 349-URL redirect audit · Cloudflare DNS + GSC sitemap resubmit. Debt: hero LCP `86baj7a9t`.
6. Still untested in RRT (optional, from the 06-18 list): Article + Breadcrumb on a couple of blog URLs; LegalService on one LP URL.

## Gotchas this session
- Rich Results Test lets an anonymous session run ~1 test, then demands Google sign-in. Sign in first if you want more than one URL per sitting. `?url=<encoded>` in the RRT address bar pre-fills AND auto-runs.
- "Eric R. Blank" showing up as a Local business in the RRT is a schema.org type-hierarchy artifact (Attorney ⊂ LegalService ⊂ LocalBusiness), not a bug in the test.

# 🗄️ SUPERSEDED — 2026-09-23 (session 5)  ·  HEAD `1cb3cb6`

**Eric's legal review came back.** His markup of the 20-page `LEGAL-REVIEW` (prepared 2026-06-22) was applied to the Astro source this session. Committed `831f8fd` (19 files) · pushed · VERIFIED LIVE on pages.dev (car-accidents, sexual-assault, rideshare spot-checked by curl: new text present, hedge gone). Linux build check before commit: 81 pages, 0 errors (built from a copy in the VM's `~/build-check`, not in the repo).

## Source of truth
Eric's marked-up docx (inline "OK / USE THIS / CHANGE" notes, no tracked changes) — H.K. has the .docx; plain-text extraction saved to the Claude project as `claude/LEGAL-REVIEW-Eric-markup-2026-09-23.md` (project doc API rejects binaries). Status box unticked / signature blank — **H.K.'s call 2026-09-23: ignore it, Eric never fills those in. His marked-up review = the approval. LEGAL SIGN-OFF GATE: CLOSED** (as of these edits; any future copy change to a Nevada Law or FAQ section reopens it for that page).

## Round 2 (same session) — /faq/ + /giveaway/ built · COMMITTED `a2151b3` · VERIFIED LIVE on pages.dev
Closes 2 of the 4 remaining legacy-URL orphans. `/es/` ×2 deliberately left alone (separate WordPress build). Linux build: **83 pages, 0 errors**; sitemap 80 URLs (404, thank-you, giveaway excluded).
- **`src/pages/faq.astro` (NEW, indexable)** — full legacy WP `/faq/` content ported: 3 groups / 19 Q&As (Personal Injury 6, Auto Accidents 7, Slip and Fall 6) + each group's phone CTA outro. Careers/privacy shell + in-page section nav + FAQPage JSON-LD (19 Questions, text flattened from the same data). Two edits vs. the WP original: (1) "Partly to blame" answer → Eric's approved comparative-negligence paragraph (WP said "less than 50%" — wrong, Eric's rule is 50% or less); (2) "property authorities" → "proper authorities" ×2. **⚠ LEGAL: this copy is the firm's old published FAQ text, NOT in Eric's 2026 review.** Flag for him: "Punitive damages are *required* by courts if malicious intent" (they're permitted/awarded, not required — NRS 42.005 oppression/fraud/malice); "one month to one year" case length. Unblocks the 2 legacy sources `/faq/personal-injury-faq/` + `/video-faq/` (rules already existed, target now 200).
- **`src/pages/giveaway.astro` (NEW, `noindex` via `active = false`)** — rules TEMPLATE only, no giveaway content. 10 section headings mirrored from the 2024 Chayanne page (Eligibility → Privacy), each "To be announced."; hero says no giveaway running + FB/IG buttons (URLs from `firm.ts`). To run a giveaway: fill `giveaway` + `rules[].text`, set `active = true`, remove `/giveaway` from the sitemap filter.
- **`public/_redirects`** +2 lines: dated comment + `/chayannegiveaway/ → /giveaway/ 301`. 342 → **343 rules**. (Header comment still says 292 — stale, cosmetic.)
- **`astro.config.mjs`** — sitemap filter now also excludes `/giveaway` (noindex page shouldn't be in the sitemap). Verified `/blog/las-vegas-motorcycle-giveaway/` still IN the sitemap (hyphen, not slash, before "giveaway").
- NOT done (ask H.K.): footer/nav link to `/faq/` — page is currently reachable only via the 2 redirects (orphan, same situation careers was in before `a414432`). One-line fix in `Footer.astro` `legalLinks`.
- Live checks: `/faq/` 200 indexable (19 h3 + 19 JSON-LD Questions), `/giveaway/` 200 `noindex,nofollow`, `/chayannegiveaway/` 301 → `/giveaway/` single hop, `/faq/personal-injury-faq/` + `/video-faq/` 301 → `/faq/` 200, sitemap has `/faq/` not `/giveaway/`. (First curl ~60 s after push saw `/chayannegiveaway/` 404 — edge propagation lag; re-test before concluding.)
- **Full 349-URL audit re-run (new `scripts/redirect_audit.py`, UNCOMMITTED):** 345 / 349 literal, **347 / 349 effective**. The 2 "fails" beyond `/es/` are stale sheet targets, not bugs: #164 `/sitemap/` (sheet `/sitemap.xml`, real `/sitemap-index.xml`) and #194 `/chayannegiveaway/` (sheet "keep", real `/giveaway/`). Update those 2 cells in the triage xlsx when the sheet is next touched.
- **⚠ NEW FINDING — no-trailing-slash gap, site-wide, pre-existing:** WordPress 301s `/foo` → `/foo/` for every URL; Cloudflare Pages `_redirects` only matches the slash form, so **343 of 349 legacy paths 404 without the trailing slash** on pages.dev (`/video-faq`, `/dog-bites-in-nevada`, …). Not caused by today's work; the audit never tested it before. Astro's own pages are fine (`/faq` → 308 → `/faq/`). Options for H.K.: (a) generator duplicates every rule minus the slash in `_redirects` (343 → 686 lines, under the 2,000 static limit, testable on pages.dev now); (b) one zone-level Cloudflare Redirect Rule at cutover (`not ends_with "/"` and no `.` → 301 path + `/`) — needs the custom domain on Cloudflare first, can't test on pages.dev; (c) ignore (GSC reports slash URLs; risk is external backlinks typed without slash). Decision pending.
- **Round 3 — COMMITTED `eac4c1f` (footer) + `1cb3cb6` (redirects + audit script) · VERIFIED LIVE.** H.K. chose (a) for no-slash + footer link for `/faq/`. Post-deploy audit: **347/349 effective; no-slash 404s 343 → 2** (the 2 are the `/es/` pair, which have no rule at all — by design). Footer FAQ link confirmed on `/about/`.
  - `public/_redirects` +340 twin rules (generated: every exact rule whose source ends in `/` → same rule minus the slash; .xml sources + no wildcards, so ordering irrelevant). **343 → 683 rules**, under the 2,000 static limit, 0 dynamic. Header comment "292" finally fixed → "683 = 343 + 340". **RULE GOING FORWARD: every new `_redirects` rule gets its no-slash twin** (or re-run the generator — logic is 6 lines in this section's python, see audit script docstring).
  - `src/components/Footer.astro` `legalLinks` + `{ label: "FAQ", href: "/faq/" }` between Careers and Sitemap → sitewide, `/faq/` no longer orphaned.
  - Linux build 83 pages OK; `dist/_redirects` 683 rules, 0 malformed.
- `scripts/redirect_audit.py` (in `1cb3cb6`) — the reusable gate. `pip install openpyxl`, then `python scripts/redirect_audit.py EBIAtriageinventory_2_WORKING.xlsx https://ericblanklaw.pages.dev`. Prints PASS/FAIL per URL + the no-slash count. Run again on cutover day against the apex.

## What changed (18 practice-area pages; workers-compensation + wrongful-death untouched — Eric OK'd every line)
- **Comparative Negligence card → Eric's paragraph + `(NRS 41.141)`** on 12 pages: bicycle, boating, brain-and-spine, bus, car, casino, dui, motorcycle, pedestrian, rideshare, slip-and-fall, truck. `dog-bites` got his dog-specific version. DUI keeps its trailing "fault rests squarely with the impaired driver" sentence. Old "51% or more" wording: 0 occurrences left. FAQ answers that already said "50% or less" (car/casino/pedestrian/slip) left as-is — consistent with the new rule text.
- **FAQ 6 "Do I have to go to court?" → "Should I accept the insurance company's settlement offer?"** + Eric's don't-sign-a-release answer on the 5 exact-match pages: car, boating, bus, dui, products-liability. Opening phrase swapped per page (car accident / boating accident / bus accident / drunk driving crash / by a defective product). Motorcycle ("go to trial?") and mass-tort ("Will I have to go to court?") variants deliberately NOT changed — Eric OK'd motorcycle FAQs; H.K. chose exact matches only.
- **motorcycle** — Helmet Law & Insurance card + helmet FAQ answer (Eric's text).
- **truck** — CDL, ELD, FMCSA now defined at first use (steps 1–2 + law card). Eric wrote "Federal Motor Carrier Safety Act" — corrected to **Administration** (it's an agency).
- **pedestrian** — Driver's Duty & Insurance card + UM/UIM FAQ answer.
- **bicycle** — Cyclist Rights & 3-Foot card; helmet FAQ question changed to "Does Nevada have a bicycle helmet law?" so Eric's "no statewide helmet law" answer fits (H.K. call).
- **dog-bites** — "How Nevada Assigns Liability" card → Eric's merged paragraph (straight quotes per site convention).
- **rideshare** — Insurance Tiers card → Eric's AB 523 paragraph; "to be confirmed against the current statute" hedge GONE. One wording fix: "Nevada typically provides contingent coverage" → "the rideshare company typically provides" (the state doesn't insure anyone).
- **boating** — Mandatory Accident Reporting card → Eric's text. NDOW was already defined at first use (step 1) — no change.
- **bus** — Claims Against Government Buses card → Eric's RTC paragraph, "Regional Transportation Commission (RTC)" spelled out.
- **dui** — punitive cap line + gloss "— the dollar limit Nevada law normally places on punitive damages" (Eric's "if people understand what a statutory cap is").
- **criminal-law** — Eric's one classification+penalties paragraph split sentence-for-sentence across the 2 existing cards (kept the 2×2 grid); fee FAQ, presumption FAQ, arraignment FAQ, "reduced or dismissed" FAQ → his text. Police + plea FAQs unchanged (he flagged, gave no text; H.K.: treat as approved).
- **mass-tort** — class-action card → his text; hero lead paragraph → his text (h1 unchanged); "multidistrict litigation (MDL)" defined at first use (How We Help).
- **products-liability** — SOL/discovery-rule card → his text.
- **school-bullying** — 2 law cards + 3 FAQs ("Does" → "Will my child have to testify…").
- **sexual-assault** — 4 law cards (all softened: "many claims", "may apply retroactively"), all 6 FAQs, hero lead paragraph. Typos fixed: "no coast" → "no cost"; "Nevada has removed" → "Nevada removed". Meta description ("often no deadline") still consistent with his kept heading.

## Decisions made this session (H.K.)
Keep NRS 41.141 cite · items Eric left blank = approved · DUI gloss = yes · FAQ 6 question = "Should I accept the insurance company's settlement offer?" · 5 exact-match pages only · per-page accident type.

## NEXT
1. ~~Commit + push~~ DONE `831f8fd`. ~~Eric signature~~ NOT NEEDED per H.K.
2. Optional: mention the 3 judgment calls to Eric next time you talk (bicycle helmet Q, criminal split, rideshare wording) — none is a legal-substance change.
3. Rich Results test on one FAQ page (JSON-LD is built from the same `faqs` array, so it should match by construction).
4. Remaining cutover gates (legal gate now closed): bar admission numbers ×3 · `/faq/` decision (legal copy — Eric's gate still applies to NEW copy) · 2× `/es/` · `/chayannegiveaway/` · day-of 349-URL redirect audit · Cloudflare DNS + GSC sitemap resubmit. Debt: hero LCP `86baj7a9t`.

## Gotchas this session
- `git add` from PowerShell warns "LF will be replaced by CRLF" for files Claude wrote from the Linux side (HANDOFF.md, _redirects, scripts/*.py). Harmless: autocrlf normalises to LF in the repo; the working copy flips to CRLF next time git touches it. Ignore the warning; don't "fix" line endings.
- 20 practice files are MIXED line endings on disk (8 CRLF, 12 LF — each file consistent). Python `newline=""` read/write preserved each. Don't "fix" this in a content commit.
- Repo `node_modules` is win32-only (esbuild/rollup binaries) — can't build from the Linux mount. Fresh `npm ci` in `~/build-check` (outside the mount) + copy `src public astro.config.mjs tsconfig.json` = working Linux build in ~3 s.
- Site convention for inner quotes is straight `'…'`, not curly. Eric's docx uses non-breaking hyphens (U+2011) — normalized to `-`.

# 🗄️ SUPERSEDED — 2026-09-23 (session 4)  ·  HEAD `9c733ae`

Tree clean · pushed · VERIFIED LIVE on pages.dev. First session since 2026-06-22. Two code commits:
- `f66b6ad` — `public/_redirects` +54 lines (51 rules + 2 comments + blank). 287 → 338 rules.
- `9c733ae` — `public/_redirects` +7 lines: 4 old WP sitemap URLs → `/sitemap-index.xml`. 338 → 342 rules. All four verified 301 → 200 single hop.

## What was wrong (and why 3 sessions missed it)
The 2026-06-22 handoff said `/faq/` was "the last unbuilt redirect **target**." True, but nobody audited redirect **sources**. The original `_redirects` generator only emitted triage rows with Action = `301 REDIRECT` (292). The 51 rows with Action = `BUILD NEW` (6), `REBUILD (landing page)` (10), `KEEP (migrate)` (35) never got a rule — and every one of those pages was built under a NEW slug (blog slugs stop-word-stripped, LP slugs shortened, `/areas-of-practice/` → `/practice-areas/`). Result: 51 legacy URLs 404'd on pages.dev, including the #1 organic asset `/google-chrome-incognito-lawsuit/` (3,247 clk), the 437-clk school-bullying LP, and `/areas-of-practice/bus-accidents/` (126 clk, T1). `CLAUDE.md` says blog URLs "MUST be preserved exactly" — they weren't, and nothing covered it. Would have torched top traffic at cutover.

## Audit method (reuse before cutover — this is the real pre-cutover gate)
All 349 legacy URLs from `EBIAtriageinventory_2_WORKING.xlsx` (project file) curl'd against pages.dev; expected target = `New Astro URL` column; PASS = 301/308 to exact target, single hop, target 200.
- **Before:** 288 / 349 OK · 56 × 404 · 5 false-flags.
- **After `f66b6ad`:** **344 / 349 OK.** All 51 new rules single-hop → 200.
- **After `9c733ae`:** **345 / 349 OK** (`/sitemap/` resolved). Bonus: `/sitemap.xml`, `/sitemap_index.xml`, `/wp-sitemap.xml` also covered — these were NOT in the triage sheet (XML sitemaps don't appear in GSC page reports). Old WP served `/sitemap/` as an HTML page and `/sitemap_index.xml` (Yoast-style) as the real index; the other two 301'd to it. **Cutover-day item: resubmit `https://ericblanklaw.com/sitemap-index.xml` in GSC.**

## Remaining 4 (all known / gated — target page does not exist)
| Legacy URL | Triage says | Status |
| --- | --- | --- |
| `/faq/` (+ `/faq/personal-injury-faq/`, `/video-faq/` → `/faq/`) | 301 → `/faq/` | UNBUILT — Eric's legal-copy gate (unchanged) |
| `/clark-county-reclamos-de-lesiones-personales-abogado-nevada/` | PRESERVE → `/es/…` | No `/es/` section exists. Spanish = separate migration per triage Summary |
| `/abogado-de-reclamo-de-lesiones-de-accidente-de-automovil-en-las-vegas-nevada/` | PRESERVE → `/es/…` | same |
| `/chayannegiveaway/` | HOLD (keep URL) | Not built, 1 clk. Decide: build / redirect / drop |

## Housekeeping noted, NOT done
- `_redirects` header comment still says "292 redirects" — stale (338 now). Cosmetic.
- Blog slug `/blog/international-students-us-colleges-face-new-challenges-under-trump-administ/` is truncated mid-word (WP import). Live + redirected; renaming = new redirect rule. Low priority.
- Untracked `_legalreview_tmp/` in repo root (from 2026-06-22 legal-review work). Left alone, not committed.
- `git status` viewed through a Linux mount shows ~38 files "M" — CRLF noise only (equal +/−). Windows `git status` is clean. Never commit from the Linux side.

## Carried forward (unchanged from session 3)
- Hero PNG 1.9 MB LCP debt — ClickUp `86baj7a9t`.
- BIG NEXT JOB: rebuild `LEGAL-REVIEW.docx` for all 20 practice pages (Notion `387c0431-1626-81c9-96e0-cd0598403d69`). Eric's sign-off = HARD gate before DNS.
- Bar admission numbers for all 3 attorneys (Eric's gate). criminal-law priceRange `86bafjx5c`. Part B headshots `86ba711eu`.
- Custom-domain cutover (Cloudflare-side; apex still WordPress as of 2026-09-22). Rich Results validation.

## Session-4 pattern worth keeping
Redirect coverage is a SOURCE-side check, not a target-side check. Re-run the 349-URL audit after any `_redirects` change and again the day of cutover. Status snapshot also saved to the Claude project as `claude/STATUS-where-we-left-off-2026-09-22.md`.

# 🗄️ SUPERSEDED — 2026-06-22 (session 3)  ·  HEAD `327b74c`

Tree clean · all pushed. This session swapped the homepage hero portrait. 2 commits:
- `b300903` — `Hero.astro` `<img>` → `/Eric_Blank_Portrait_20260612.png`; `width`/`height` → 1122×1402 (same 4:5 ratio, so `object-cover`/`max-w-sm` layout unaffected; `alt`/`class` untouched).
- `327b74c` — added the portrait asset itself. NEAR-MISS: the markup (`b300903`) shipped before the asset was committed — `327b74c` closed the live-404 risk. Lesson: asset + reference must land together (scope `git add` to both).

## Standing flag
- Hero is now a **1.9 MB PNG above the fold** = LCP debt. Optimization owed (resize ~768px + convert WebP/JPG → ~50–150 KB; same filename = no code change). ClickUp `86baj7a9t`.

## BIG NEXT JOB
- Rebuild `LEGAL-REVIEW.docx` for all 20 practice-area pages — do in a FRESH chat. Full spec in Notion checkpoint page `387c0431-1626-81c9-96e0-cd0598403d69`.

## Still gated / carried forward
- `/faq/` — last unbuilt redirect target; gated on legal-copy risk (Q&A restates SOL/fees/etc → Eric's gate). Two legacy URLs (`/faq/personal-injury-faq/`, `/video-faq/`) still 301 to a `/faq/` that 404s until built.
- Bar admission numbers/years missing for all 3 attorneys (Eric's gate).
- Eric's `LEGAL-REVIEW.docx` sign-off = HARD gate before DNS cutover.
- Custom-domain cutover (Cloudflare-side; apex still WordPress).
- Rich Results validation.
- criminal-law priceRange — ClickUp `86bafjx5c`.

## Deferred
- Part B about-card headshots (Miller/Hernandez `photo:null`) — waiting on hi-res portrait images. ClickUp `86ba711eu`.

# 🗄️ SUPERSEDED — 2026-06-22 (session 2)  ·  HEAD `a414432` (about/careers/footer)

Tree clean · all pushed. This session shipped 3 commits:
- `b9b9af8` — replaced `[Bio details to be added.]` placeholder card blurbs for Miller + Hernandez on `/about/` (condensed from approved bio-page facts; no new claims). Last visible-placeholder problem on the site = GONE.
- `129f5a5` — built `/careers/` (page 81; evergreen copy, info@ericblanklaw.com apply path; indexable, slashed canonical; mirrors privacy-policy shell). Was 404, now 200 once deployed.
- `a414432` — added Careers link to footer legalLinks array (sitewide, all 81 pages). /careers/ no longer orphaned.

## OPEN / NEXT
- `/faq/` is now the LAST unbuilt redirect target. GATED: legal-copy risk (FAQ answers restate SOL/fees/etc → Eric's gate). Park until Q&A copy + gate sorted. Two legacy URLs (`/faq/personal-injury-faq/`, `/video-faq/`) still 301 to a `/faq/` that 404s until built.
- Part B (about-card headshots) still open & unstarted: `photo:null` on Miller/Hernandez cards. Landscape headshots (363×289 / 537×427) don't fit `aspect-[2/3]` portrait frame + low-res. Needs frame tweak OR portrait crops OR higher-res images. Decision not yet made.
- Bar admission numbers/years still missing for all 3 attorneys (Eric's gate).
- Eric's `LEGAL-REVIEW.docx` sign-off = hard gate before DNS cutover.

# 🗄️ SUPERSEDED — 2026-06-22 (attorney cluster)  ·  HEAD `9eff5de`

## One line
Attorney bio-page decision RESOLVED and the full `/attorneys/` cluster shipped (index + 3 bios) + all downstream link/schema cleanup. 5 commits, all pushed, tree clean, in sync.

## Commits this session
- `7e1a4df` feat — Eric Blank bio `/attorneys/eric-blank/` (real confirmed copy; canary, shell aligned to privacy-policy)
- `7c1e83e` feat — Fikisha Miller + Robert Hernandez bios + headshots (real copy from Eric; exact-case img src, intrinsic dims)
- `1d669c3` feat — `/attorneys/` index (3-card grid, self-contained data)
- `38f8b84` fix — repoint 4 body links (about.astro ×3 + AboutEric.astro ×1) `/our-firm/` → `/attorneys/` direct
- `9eff5de` feat — `attorneyNode.url` in firm.ts (`/attorneys/eric-blank/`) + stale TODO removed; propagates sitewide incl. criminal-law spread

## URL scheme LOCKED
`/attorneys/` parent + NO middle initial: `/attorneys/eric-blank/`, `/attorneys/fikisha-miller/`, `/attorneys/robert-hernandez/`. Matched the `_redirects` map (authoritative). Display names keep initials; slugs don't.

## Top open items (no gate — buildable next)
1. **Live `[Bio details to be added.]` placeholders on `/about/`** — Fikisha/Robert team cards still show this publicly. TOP of next list. Needs short summary copy + card-frame decision (landscape headshots crop in the `aspect-[2/3]` frame; bio pages use natural-ratio `h-auto` instead).
2. `/faq` + `/careers` — last 2 unbuilt redirect targets (down from 8). Same shell pattern.

## Still gated
- Bar numbers missing for ALL THREE attorneys (Eric incl.) — load-bearing schema field, for Eric's review.
- Eric's `LEGAL-REVIEW.docx` sign-off = hard gate before DNS cutover. Bio facts ride this same gate.
- Custom-domain cutover (apex still WordPress); Rich Results validation; criminal-law priceRange (`86bafjx5c`).

## Corrections
- Fikisha Miller is NOT a two-person name collision — the Nashville/TN history is hers (relocated to LV 2014). Prior ClickUp note corrected.

## Don't-forget
Verify against pages.dev (NOT apex). Canonical lives in BaseHead. No `src/layouts/` — mirror existing page shells. Image src must be exact-case (Cloudflare serves case-sensitively). One change at a time, explicit filenames, no `git add .`, recon-first. Close: push → HANDOFF → Notion → ClickUp.

# 🗄️ SUPERSEDED — 2026-06-22 (privacy/terms)  ·  HEAD `d6cbd29`

> Newest-on-top. The `🗄️ SUPERSEDED` section below was the prior current-state;
> kept as history. Patterns + Notion/ClickUp IDs there still apply unless noted here.

**In sync with origin/main, tree clean. Two new pages + a footer fix shipped and
VERIFIED LIVE on pages.dev.** Prior HEAD was `7146d88` (docs commit); last code
commit before this round was `e4b3f02`.

## Commits this round (on top of 7146d88)
| Commit | Change |
| --- | --- |
| `24bb4a2` | feat: privacy-policy + terms-of-use pages. Both LIVE, indexable (no noindex), 200 on pages.dev. Mirror the 404/contact pattern; NO hardcoded canonical (BaseHead fallback emits the slashed canonical). |
| `d6cbd29` | fix: footer legal links. `/privacy-policy` → `/privacy-policy/`, `/terms` → `/terms-of-use/`, `/sitemap` → `/sitemap-index.xml`. Were: `/terms` 404, `/sitemap` 404, `/privacy-policy` no-slash 308. All three now resolve 200 (verified in dist sitewide + live). |

## Verified live (pages.dev)
- `/privacy-policy/` → 200 ✓ · `/terms-of-use/` → 200 ✓ · `/sitemap-index.xml` → 200 ✓
- Legacy `/term-of-use/` (singular) → **301 → `/terms-of-use/` → 200, SINGLE HOP** ✓
  (the existing `_redirects` rule now lands on a real page; the new page slug was
  chosen PLURAL to match that redirect target — building singular would have been
  shadowed by the rule).
- Footer legal links all resolve (no 404s).

## DONE this round
- ✅ `/privacy-policy/` + `/terms-of-use/` built — resolves **2 of the 8** missing
  redirect-target 404s.
- ✅ Footer legal links corrected (3 hrefs).

## Open items (delta from the SUPERSEDED section)
- **NEW — Naming-consistency sweep:** confirm nothing in codebase / content /
  sitemap still references **singular `/term-of-use/`** as a DESTINATION. Canonical
  is plural `/terms-of-use/`. The legacy singular→plural redirect is correct and
  verified live — this is a reference sweep, NOT a redirect fix.
- **Still to build** (missing redirect targets): `/faq`, `/careers`, `/attorneys`
  + 3 bios (`/eric-blank`, `/robert-hernandez`, `/fikisha-miller`). Bios gated on
  the bio-page decision. (privacy/terms now DONE — removed from this list.)
- Carried unchanged: attorney bio-page decision (ClickUp `86ba711eu`, unblocks
  `/our-firm/eric-r-blank/` body links + `attorneyNode.url` + Wave 2 schema);
  custom-domain cutover (apex still WordPress); Rich Results validation;
  criminal-law priceRange (ClickUp `86bafjx5c`); Phase 4 leftovers.

## Key IDs (current)
- HEAD `d6cbd29` | this round `24bb4a2`, `d6cbd29` | prior code commit `e4b3f02`
- Earlier session commits + Notion / ClickUp IDs: see the SUPERSEDED section below.

---

# 🗄️ SUPERSEDED — 2026-06-18 (PM)  ·  HEAD `e4b3f02`

> Newest-on-top. Everything below the `---` rule is prior state, preserved
> as historical record. Read this section first.

**Tree clean, all pushed. 4 fixes shipped this session (A/B/C/D), all VERIFIED
LIVE on pages.dev.** Came in for the trailing-slash fix; verify-don't-assume
caught two pre-existing bugs (infinite redirect loop + sitewide soft-404) and
fixed both.

## Commits this session (on top of f18791f)
| Job | Commit | Fix |
| --- | --- | --- |
| A | `21c87d2` | Canonical + og:url → trailing slash, centralized in BaseHead (1-line, file-ext guard). Fixed all 37 hardcoded no-slash literals; no-op for the 36 correct pages. |
| B | `b85b3df` | All 292 `_redirects` targets slashed → killed 2-hop chains (single hop now). Lyft redirect confirmed single-hop live. |
| C | `8af7053` | Removed 5 self-referential redirect rules (`/blog/`, `/contact/`, `/faq/`, `/careers/`, `/privacy-policy/` → each redirected to itself) causing INFINITE LOOPS. `/blog/` + `/contact/` shadowed real built pages → were UNREACHABLE. Un-shadowed; ~65 inbound `/blog/` redirects now resolve. |
| D | `e4b3f02` | Added `src/pages/404.astro` (was missing entirely) → fixed sitewide SOFT-404 (no 404 page meant homepage served at HTTP 200 for every bad URL). noindex=true, on-brand. Real 404 status confirmed live. |

## Patterns established this session (reuse)
- **Canonical is centralized in `BaseHead.astro`** — one place emits the
  canonical + og:url, normalized to trailing slash w/ file-extension guard.
  Pages passing NO canonical prop fall back to pathname (correct slash).
  DO NOT re-add per-page hardcoded canonical literals.
- **`_redirects` edits:** transform to TEMP file → diff old-vs-new to prove
  ONLY the intended change → apply. Preserve column whitespace (perl/sed, NOT
  `awk OFS="\t"` which collapses alignment). Verify dist/_redirects == source
  after build.
- **Verify against pages.dev, NOT apex.** Apex `ericblanklaw.com` still serves
  OLD WordPress (X-Powered-By: PHP). New build is pages.dev-only until cutover.
- **Cloudflare edge propagates mid-probe** — re-run live checks after ~1-2 min
  before concluding (saw 200 then 404 on the same URL seconds apart this session).

## New open item from this session
- **8 missing redirect targets now return clean 404s** (were soft-404
  homepage-200 pre-D): `/attorneys` + 3 bios (`/eric-blank`,
  `/robert-hernandez`, `/fikisha-miller`), `/faq`, `/careers`,
  `/privacy-policy`, `/terms-of-use`. 13 redirect lines feed these. Correct
  behavior, but these legacy URLs hit a 404 until the pages exist.
  **`/privacy-policy` + `/terms-of-use` likely pre-launch must-haves — raise
  with Eric.** Attorney bios gated on the bio-page decision.
- **404 self-canonicalizes to `/404/`** (BaseHead emits canonical
  unconditionally). Benign on a noindex page. Optional future JOB D-2: make
  BaseHead canonical conditional. Low priority.

## Still open (carried, unchanged)
- Attorney bio-page decision (ClickUp `86ba711eu`) — unblocks
  `/our-firm/eric-r-blank/` body links (AboutEric.astro:81, about.astro:29),
  `attorneyNode.url`, and Wave 2 schema rollout.
- Custom-domain cutover — apex still WordPress; handle Cloudflare-side, NEVER
  add noindex/Disallow in-repo (would ship to prod).
- Rich Results validation (pending redeploy).
- criminal-law priceRange call (ClickUp `86bafjx5c`) — Eric's judgment.
- Phase 4 leftovers: Wave 2 `attorneyNode` rollout (~30 pages), title/meta
  verification, OG tags + og-default.jpg recon, blog in nav, Adobe Stock heroes.

## Key IDs (current)
- HEAD `e4b3f02` | session commits `21c87d2`, `b85b3df`, `8af7053`, `e4b3f02`
- Notion parent `36fc0431-1626-8131-9050-ebee84fda8b9`
  | this session log `383c0431-1626-8130-9c0f-eb8005d98cc9`
- ClickUp: Phase 4 `86baf0x59` | Phase 5 Redirect Map `86baf0x9v`
  | Pre-Cutover Gate `86baf0xf1` | criminal-law priceRange `86bafjx5c`
  | bios/broken-link `86ba711eu`

---

# HANDOFF — Phase 4 SEO Parity (firmNode rollout + Wave 2 attorney consolidation COMPLETE)

**Last updated:** 2026-06-17, end of session. **HEAD at this write:** c69d30e.

## What Batch C is
Killing the 31× duplicated firm NAP in the JSON-LD @graph. Created ONE shared
data module — `src/data/firm.ts` — exporting `firmNode` (@id `https://ericblanklaw.com/#legalservice`)
and `attorneyNode` (@id `https://ericblanklaw.com/#attorney`). Every page imports the
shared node into its @graph instead of re-declaring the NAP inline.

Pattern: import `firmNode`, put it FIRST in the @graph, then slim the page's own
page-scoped `#service` LegalService node — remove inline telephone/address/areaServed,
add `provider: { "@id": "https://ericblanklaw.com/#legalservice" }`, keep the page's
own name/serviceType/url/image/(priceRange)/employee + its own `#service` @id.

## Decisions locked
- Option 1: full firm node on every page, all sharing one @id (self-valid per page,
  no dangling cross-doc refs — correct for a static site). Source = one TS module.
- @type stays LegalService. Shared node = the homepage's RICHER node (email, geo,
  hours, 5 sameAs, 8-entry areaServed). firmNode omits per-page `description`.
- attorneyNode has NO url (the /attorneys/eric-r-blank bio doesn't exist yet — a url
  would be a sitewide 404 in schema). TODO comment is in firm.ts. Tracked in ClickUp.
- Homepage attorney: kept its description via `{ ...attorneyNode, description: "..." }`;
  dropped the stale url by omission (killed the schema 404).
- Attorney consolidation = WAVE 2, deliberately deferred (see below).

## Progress
- ✅ firm.ts created + committed (e6429bb).
- ✅ ALL 20 practice-area pages wired to firmNode. Waves 1–4 (0eb591d, 43f7284,
  85f499c, fb77bf2) covered only 19 — wrongful-death.astro silently slipped through
  ALL four waves and kept shipping duplicated inline NAP. The "20/20" claimed at
  fb77bf2 was actually 19/20. Discovered during Wave 2 (its missing firmNode import
  surfaced when the attorney swap failed); backfilled in 4dbbde3 (firmNode wiring +
  attorney consolidation, body-copy diff verified empty). NOW genuinely 20/20.
- ✅ ALL 10 LP pages wired (canary las-vegas-car-accident 1de1928 + batch of 9 8c3b454).
  LPs were uniform — no FAQPage, standard Lightbox import anchor, priceRange on all 10.
- ✅ homepage (index.astro) wired (e914362). SPECIAL CASE done: replaced its inline
  canonical #legalservice + #attorney nodes with `{ ...firmNode, description }` and
  `{ ...attorneyNode, description: "..." }`. Stale schema Attorney.url 404 dropped.
  index.astro is now the FIRST and ONLY consumer of attorneyNode.

**firmNode rollout = 31/31 pages COMPLETE.** firm.ts is the single source of truth
for the firm NAP. The duplicated inline NAP that started this batch is gone.

## Wave 2 — COMPLETE (30/30)
- ✅ Attorney node consolidated across all 30 remaining pages. Every page now sources
  #attorney from shared attorneyNode (car-accidents canary 603a418, batch of 27 18e1b3a,
  wrongful-death 4dbbde3, criminal-law c69d30e). firm.ts is now single source of truth
  for BOTH firm (#legalservice) AND attorney (#attorney) across all 31 schema pages.
  All inline attorney nodes gone. Each page GAINED worksFor → #legalservice (the inline
  nodes lacked it — lossless + additive).
- criminal-law jobTitle was NOT auto-corrected to "Personal Injury Attorney". DELIBERATE
  DECISION to keep generic "Attorney" via `{ ...attorneyNode, jobTitle: "Attorney" }` —
  "Personal Injury Attorney" is inaccurate schema labeling on a criminal-defense page
  (NRPC 7.1 — every page is a separate advertisement). criminal-law now has TWO
  deliberate per-page overrides: no priceRange + jobTitle "Attorney".

## Still open
- ⬜ BROKEN BODY LINKS (distinct from the schema fix): two live user-facing links to
  /our-firm/eric-r-blank/ still 404 — AboutEric.astro:81 (homepage CTA button) and
  about.astro:29 (bioUrl). GATED on the bio-page decision: when the real
  /attorneys/eric-r-blank page exists (alongside Miller/Hernandez bios), fix both links
  AND add url to attorneyNode in one pass — they all resolve together. Don't guess a
  destination (e.g. /about) before that decision.
- ⬜ VALIDATE in Google Rich Results Test once Cloudflare redeploys: LegalService on a
  couple practice + LP URLs, Article+Breadcrumb on a couple blog URLs.
- ✅ RESOLVED: 2 untracked logos deleted. ERB_Logo_W.png was a byte-identical dup of
  tracked Eric_Blank_Injury_Attorneys_Logo_White.png (still in use); ebl-logo.png was
  a unique unused orphan (no refs, no intent signal). Both removed; tree clean.

## Outlier files (learned during rollout)
- criminal-law.astro + sexual-assault.astro: imports stop at ContactForm (no Lightbox
  import) — firmNode import goes after ContactForm, not Lightbox.
- criminal-law #service node has NO priceRange (correct — criminal defense isn't
  contingency; a contingency claim there is false). Keep it priceRange-free.
- criminal-law Attorney node deliberately keeps jobTitle "Attorney" (NOT the canonical
  "Personal Injury Attorney") via spread override. This is intentional, not drift — do
  not "fix" it to match the shared node.

## Flagged for Eric (logged in ClickUp task 86bafjx5c)
- criminal-law: the shared firm node still renders priceRange "Contingency Fee…" on
  that page (it's the firm-wide node). Service node is clean; firm node isn't.
  Bar-advertising judgment call — Eric to decide if firm-level contingency language is
  OK on the criminal page or if priceRange should leave the shared node entirely.

## Standing rules
Recon read-only before edits. One change at a time, explicit filenames, no `git add .`,
git status before+after, build before push, push every commit.
