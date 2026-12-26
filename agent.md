# Repository Agent Governance (`agent.md`)

This file is the governance contract for AI agents operating on this repository.

## 1) Scope

This policy applies to any AI agent that reads, reviews, edits, or opens pull requests in this repository.

## 2) Required governance layers

- Policy file: `agent.md` (this file)
- Agent registry: `.github/agents/registry.yml`
- Enforcement workflow: `.github/workflows/governance-lite.yml`

## 3) Core rules

1. `main` must be protected and merged only through pull requests.
2. All PRs require at least one approval from:
   - `editorial-reviewers`, or
   - `admins-documentation`.
3. If a PR is opened by:
   - a member of `editorial-reviewers`, or
   - a registered AI agent,
   and the PR deletes file(s), then at least one approval from `admins-documentation` is required.
4. Only registered AI agents with `status: active` in `.github/agents/registry.yml` may operate as PR authors.

## 4) Agent registration requirements

Each registered agent must define:

- `id` (unique)
- `name`
- `github_actor` (exact PR author login for that agent)
- `owner`
- `status` (`active` or `inactive`)
- `type` (`ai`)
- `capabilities` (subset of `review`, `edit`, `publish`)
- `allowed_paths` (path globs)

## 5) Decision semantics

- `block`: must fail governance check
- `warn`: advisory (does not fail)
- `pass`: compliant

## 6) Enforcement precedence

If there is any conflict:
1. Branch/ruleset protection
2. `governance-lite.yml` enforcement
3. `agent.md` policy text

## 7) Change control

Governance updates must be made in PRs and reviewed by `admins-documentation`.
