---
name: checking-doc-impact
description: 'Triage code or ticket changes to determine whether nuxeo-documentation updates are required. Outputs only a verdict plus evidence-backed findings for downstream repository-targeted section mapping and drafting.'
argument-hint: 'PR number or branch name; optionally a Jira issue key; optionally target stream/path hint in nuxeo-documentation'
---

# Documentation Impact Triage (Repository-First)

Analyze a change set and decide whether updates are required in the
`nuxeo-documentation` repository. This skill produces a triage verdict only.
It does not place content into final sections and does not draft final Markdown.

## When to Use

- First step for any documentation automation flow.
- Before section targeting or drafting.
- For ticket-driven, PR-driven, or user-requested functionality documentation.

## Inputs

| Input | How to provide |
|---|---|
| Change source | PR number, branch name, or pasted diff |
| Jira issue (optional) | Issue key (for context, scope, intent) |
| Target hint (optional) | Stream/path hint like `lts-2025/server/server` |

If no PR/branch is provided, use current branch diff against `main`.

## Procedure

### 1) Gather evidence

Collect and read:
- code diff and changed files
- PR metadata (title/body)
- Jira context if provided

Record only facts that are explicit in evidence.

### 2) Determine documentation impact

Classify changes as:

**Documentation required** when changes introduce or alter user/operator/maintainer behavior, for example:
- new or removed configuration
- changed defaults with behavioral impact
- new procedures, prerequisites, limits, compatibility constraints
- breaking behavior changes
- new UI/API capabilities exposed to users

**Documentation not required** when changes are only:
- internal refactors with no external behavior change
- version bumps with no doc-facing behavior delta
- test-only or tooling-only changes
- formatting/comment-only changes

If uncertain, mark as **ambiguous** and emit explicit questions.

### 3) Propose repository documentation scope

For each doc-impacting finding, map likely repository scope category:
- feature/addon docs
- server/admin docs
- user docs
- release notes/migration

Do not choose exact file yet; downstream skill resolves exact path/section.

### 4) Produce triage output

#### If docs are not required

Output:

```md
## Documentation Verdict: Not Required

- Source: <PR/branch/ticket>
- Reason: <specific evidence-based reason>
- Files reviewed: <count and key paths>
```

Stop. Do not invoke downstream drafting skills.

#### If docs are required

Output:

```md
## Documentation Verdict: Required

- Source: <PR/branch/ticket>
- Jira context: available | unavailable | not provided
- Breaking changes detected: Yes | No
- Target stream hint: <provided or inferred>

### Findings

#### [F1] <short finding title>
- Source files: <paths>
- Audience: User-facing | Operator-facing | Maintainer-facing
- Change type: New feature | Behavior change | Breaking change | Configuration | Procedure
- Summary: <evidence-backed summary>
- Candidate scope: <high-level doc scope category>

### Ambiguous Items

#### [A1] <short title>
- Why ambiguous: <reason>
- Needed confirmation: <question for developer/SME>
```

## Downstream contract

Pass the full required-verdict output to:
1. `locate-doc-section`
2. `draft-doc-content`

## Quality checks

- Verdict is explicit (`Required` / `Not Required`).
- Every finding is evidence-backed.
- No invented defaults, values, steps, or behavior claims.
- No final section/file edits are produced in this skill.
