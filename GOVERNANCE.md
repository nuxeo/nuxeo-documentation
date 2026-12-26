# Governance

Teams: `developers`, `editorial-reviewers`, `admins-documentation`.

## Rules

1. **Main branch protection**
   - No direct pushes or direct merges to `main`.
   - All changes to `main` must go through pull requests.

2. **Required review for all PRs**
   - Every PR must be approved by at least one reviewer from:
     - `editorial-reviewers`, or
     - `admins-documentation`.

3. **Deletion safeguard for editorial/AI PRs**
   - If a PR is opened by:
     - a member of `editorial-reviewers`, or
     - a registered AI agent,
   - and the PR deletes one or more files, the PR must be approved by at least one member of `admins-documentation`.

4. **Only registered AI agents are allowed**
   - AI agents may operate on this repository only if they are registered and active in:
     - `.github/agents/registry.yml`

## Enforcement

Governance is enforced through:

- branch protection / rulesets on `main`
- `.github/CODEOWNERS`
- required status check:
  - `.github/workflows/governance-lite.yml`
- policy contract:
  - `agent.md`
