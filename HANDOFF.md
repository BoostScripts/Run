# Handoff

- The GitHub Actions workflow is the only deployment authority for this Vercel project. Keep the project disconnected from Git; otherwise Vercel's native Git integration deploys this orchestration repository itself and replaces the generated script site with an empty 404 deployment.
- The workflow disconnects any Vercel Git link and verifies that the project `link` is absent before each deployment.
- After changing this setting, verify it with a commit that does not touch the workflow: it must create neither a Vercel commit status nor a deployment, and production must remain unchanged.
- Scripts are collected from root-level `*.sh` files in every repository visible to `SOURCE_REPOS_TOKEN`. Basenames must be unique across repositories.
- CI assembles a normal static `public/` site and generates `vercel.json` only in the temporary build directory. Do not add a tracked `vercel.json` or hand-build `.vercel/output`.
- CI deploys with `--skip-domain`, compares every `.sh` and extensionless URL byte-for-byte on the protected candidate, promotes only after all checks pass, and repeats all checks on `scripts.m0nius.com`.
- `VERCEL_AUTOMATION_BYPASS_SECRET` is a 32-character GitHub Actions secret registered with Vercel for candidate verification.
- The remote build and end-to-end checks add roughly 40 seconds to an infrequent deployment and no runtime cost for users.
