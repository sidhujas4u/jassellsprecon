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
