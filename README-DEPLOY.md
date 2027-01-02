# Jas Sidhu Preconstruction Team — jassellsprecon.ca

Deployable static site package (built 2026-12-22). Full step-by-step:
`jassellsprecon-deploy-steps.md` (sent with this package).

- 155 projects in `projects.json` (Townhouse 65, Detached 41, Commercial 34, Condo 9, Semi-Detached 6)
- Browse minimum-info thumbnails; click a project → lead gate → full reveal after submit
- Sales centre location is never shown anywhere
- Lead forms: name / email / mobile / interest / city / home type / budget,
  anti-spam validation + honeypot + timing trap live; Turnstile wired, inactive
  until the site key is added in `app.js` (`TURNSTILE_SITE_KEY`)
- Backend = Decap `/admin` behind GitHub login (manual property upload,
  landing-page hide/reveal name). No public backend page. CRM = HubSpot
  (own form, TODO in `app.js` `HS_FORM`) + optional Worker in `worker/`
  (leads KV + Turnstile verify, not deployed)
- Tawk.to: TODO placeholder in pages — paste this site's own property embed
- `.assetsignore` excludes `.git` and `worker/` from the public assets
  (prevents the Cloudflare "Asset too large" .git pack error)

## Project-count rule (Jas, 2026-12-26)
Whenever projects are added/removed, update the project-count number everywhere in the same deploy: meta/OG/Twitter descriptions, schema, hero/FAQ/gate wording, city-page browse-all links, and sitemap. Visible counts marked `data-project-count` (and stat counters) auto-update from projects.json/PROJECTS.length; static meta/schema cannot, so change those numbers manually to match. Current count: 155.

## All-websites update rule (Jas, 2026-12-28)
From now on, whenever projects are added/removed or project data/counts
change, update ALL FOUR websites in the same go — builderspropertyhub.ca,
preconstructiondeals.ca, jassellsprecon.ca and jassells.ca — including
count wording everywhere and each sitemap, then deploy and verify all four
live. Do not update only some sites unless Jas explicitly scopes it to
specific site(s) for that batch. (Brand separation still applies: each
site keeps its own branding, forms, chat and gate style.)

## Cover image rule — no logos/signs (Jas, 2026-12-28)
Project cover images must be simple plain images only: NO realtor/brokerage
logos or signs (incl. REALTOR® "R" logo, brokerage watermarks/names),
no builder/project marketing posters, names or price text baked in.
Audit every new cover (corners + bottom watermark) before adding; crop or
replace with a plain image/placeholder if any logo/sign/text appears.
Apply on all four websites in the same go.

## Anonymous lead-form funnel tracking (Jas, 2026-12-30)
Counts only — NO partial personal-info capture. Events: `view` (lead form
became visible / gate opened), `started` (first real field input),
`submitted` (HubSpot submissions API returned OK — not just a click).
Deduped per browser session per page+form+project. Stored as aggregate
counters by date (America/Toronto) / site / event / form / page / project
slug in Cloudflare KV (`FUNNEL_KV`, bound in the jassells Worker, which
hosts the shared endpoint `POST https://www.jassells.ca/api/funnel`;
site is derived from the Origin allowlist of the 4 sites + www).
No name/phone/email/IP/user-agent/fingerprint is sent or stored.
Snippet marker: `jas-funnel-v20261230` (app.js + calculators.html on the
3 brand sites; inline in index.html on jassellsprecon.ca and jassells.ca).
Report: `GET https://www.jassells.ca/api/funnel/report?days=7` with header
`X-Funnel-Key` — key is NOT in any repo; Muse keeps it in the private
local file `~/workspace/cloudflare-site/funnel-private/report-key.txt`
(worker stores only its SHA-256). Jas: just ask Muse "form funnel report
last 7 days" for view/started/submitted + drop-off per site.
Limits: ad-blockers/privacy browsers may block beacons; counts are
directional, and a session that submits then starts again counts once.

## Quick Links + filter counts rule (Jas, 2027-01-01)
Footer Quick Links (Projects by City / City Deals) show live project counts
per major city and per type, matching the city/type filter dropdown counts
exactly (e.g. All cities (155), Toronto (12), Townhouse (65)). Both are
computed in JS from the same project data (projects.json on the 3 brand
sites, PROJECTS on jassells.ca; marker jas-quick-links-v20270101), so they
auto-update together whenever projects are added/removed — in the same
all-four-websites deploy, verify Quick Links + dropdown counts still match
on all 4 sites (root + www, mobile). Major cities = cities with 2+ projects
plus Barrie, busiest first; cities with a dedicated city page link there,
others link to the filtered browse view. If a new city reaches 2+ projects
it appears automatically; add a dedicated city page only as a separate SEO
decision. Brand separation still applies (own label/links per site).
