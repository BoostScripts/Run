# Handoff

- The deploy workflow discovers repositories from `GITHUB_REPOSITORY_OWNER` and shallow-clones every repository visible to `SOURCE_REPOS_TOKEN`. That token needs metadata and contents read access to private sibling repositories; the workflow's default `GITHUB_TOKEN` cannot provide cross-repository access.
- Only root-level `*.sh` files are published, preserving the previous behavior. Clone time and network usage now scale with the total size and count of repositories in the organization, though `--depth 1` limits history transfer.
