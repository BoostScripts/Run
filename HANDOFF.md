# Handoff

- Deploy this project as a normal static site from `public/`; the workflow generates its temporary `vercel.json` inline. Do not hand-write `.vercel/output` and pass it to `vercel deploy --prebuilt`. The December 2026 outage occurred at that boundary: the input artifact contained every script, but the Ready production deployment served `NOT_FOUND` for every asset.
- A production candidate is created with `--skip-domain`, every `.sh` and extensionless asset is compared byte-for-byte through authenticated `vercel curl`, and only then is it promoted. The public domain is checked again after promotion.
- The generated `index.html` is a minimal health asset used by `vercel deploy --verify`. That command creates or reuses Vercel's Protection Bypass for Automation secret so candidate checks reach the deployment instead of the SSO page.
- `SOURCE_REPOS_TOKEN` must be able to list the `BoostScripts` organization and clone its private repositories. Only root-level `*.sh` files are published.
- Script basenames must be unique across source repositories. The assembly step fails instead of silently overwriting a duplicate.
- The site currently contains only about 100 KB of source scripts. Exact rewrites preserve extensionless URLs without duplicating assets; verifying both URL forms adds network requests to the infrequent deployment job but no runtime cost for users.
