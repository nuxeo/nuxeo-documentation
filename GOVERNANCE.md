# Governance

Teams: `developers`, `editorial-reviewers`, `admins-documentation`.

1. Nobody pushes to `main`; all changes go through pull requests. Developer PRs need approval from editorial-reviewers or admins-documentation.
2. Developers creating/deleting a markdown file or folder need two approvals: one from editorial-reviewers/admins-documentation and one from developers.
3. Editorial-reviewers/admins creating/deleting a markdown file or folder need approval from another editorial-reviewers member. An assigned developer reviewer must also approve.
4. Developers cannot change the front matter (metadata) of existing markdown files.
5. Only editorial-reviewers and admins-documentation may modify or delete `toc.yml` and `originids.json`.

Enforced by the `main-governance` ruleset, `.github/CODEOWNERS` and the required `governance` check (`.github/workflows/governance.yml`, which needs a `GOVERNANCE_TOKEN` secret with `read:org`).
