# Handoff

- Deploy this project as a normal static site from `public/`; the workflow generates its temporary `vercel.json` inline. Do not hand-write `.vercel/output` and pass it to `vercel deploy --prebuilt`. During the December 2026 incident, Vercel marked the prebuilt deployments Ready even when the production domain served `NOT_FOUND` for every asset.
- A production candidate is created with `--skip-domain`, every `.sh` and extensionless URL is compared byte-for-byte through an authenticated request, and only then is it promoted. The public domain is checked again after promotion.
- `VERCEL_AUTOMATION_BYPASS_SECRET` is stored as a GitHub Actions secret and registered idempotently through Vercel's official project API. Candidate requests send it in the `x-vercel-protection-bypass` header so checks reach the deployment instead of the SSO page.
- `SOURCE_REPOS_TOKEN` must be able to list the `BoostScripts` organization and clone its private repositories. Only root-level `*.sh` files are published.
- Script basenames must be unique across source repositories. The assembly step fails instead of silently overwriting a duplicate.
- The site currently contains only about 100 KB of source scripts. Exact rewrites preserve extensionless URLs without duplicating assets; verifying both URL forms adds network requests to the infrequent deployment job but no runtime cost for users.
