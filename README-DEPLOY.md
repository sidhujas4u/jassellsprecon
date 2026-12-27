# Jas Sidhu Preconstruction Team — jassellsprecon.ca

Deployable static site package (built 2026-12-22). Full step-by-step:
`jassellsprecon-deploy-steps.md` (sent with this package).

- 110 projects in `projects.json` (Commercial 14, Detached 33, Townhouse 20, Condo 2, Semi-Detached 1)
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
Whenever projects are added/removed, update the project-count number everywhere in the same deploy: meta/OG/Twitter descriptions, schema, hero/FAQ/gate wording, city-page browse-all links, and sitemap. Visible counts marked `data-project-count` (and stat counters) auto-update from projects.json/PROJECTS.length; static meta/schema cannot, so change those numbers manually to match. Current count: 110.
