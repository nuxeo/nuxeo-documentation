---
name: locate-doc-section
description: 'Map triage findings to exact file paths and insertion points inside nuxeo-documentation (Markdown + toc.yml aware). Produces a repository section map consumed by draft-doc-content.'
argument-hint: 'Required-verdict findings from checking-doc-impact; optional stream/path hint'
---

# Repository Section Locator

Given findings from `checking-doc-impact`, determine the exact target location
inside `nuxeo-documentation` where each finding should be documented.

This skill produces section mapping only. It does not draft final Markdown.

## When to Use

- After `checking-doc-impact` returns `Documentation Verdict: Required`.
- Before `draft-doc-content`.

## Inputs

| Input | How to provide |
|---|---|
| Findings list | Full output from `checking-doc-impact` |
| Stream/path hint (optional) | Example: `lts-2025/server/server` |

## Repository placement rules

Use repository conventions:
- versioned streams: `lts-2016`, `lts-2017`, `lts-2019`, `lts-2021`, `lts-2023`, `lts-2025`
- current-product trees (for example `nuxeo-cloud/current`, `studio/current`)
- topic folders commonly use `index.md`
- navigation is controlled by local `toc.yml`

## Procedure

### 1) Parse findings

For each `[F#]`, extract:
- change type
- audience
- breaking flag
- summary
- source files

### 2) Map finding to documentation domain

Choose best-fit domain:
- `addons/*`
- `server/server`
- `user-documentation/*`
- `developer-documentation/*`
- `web-ui/web-ui`
- release/migration sections when breaking changes apply

### 3) Resolve exact target file and insertion point

For each finding, determine:
- target stream root (from hint or best evidence)
- target Markdown file path:
  - existing topic `index.md` when relevant
  - new topic folder + `index.md` only when no suitable existing file
- insertion point:
  - heading level (`#`, `##`, `###`)
  - section title

### 4) Determine toc impact

For each new page/section requiring navigation update:
- identify exact `toc.yml` file to edit
- define required insertion location relative to neighboring entries

### 5) Produce section map

Output:

```md
## Repository Section Map

### [F1] <finding title>
- Target stream: <e.g., lts-2025>
- Target file: <repo-relative path>
- Section heading: <exact heading or "new section">
- Action: Update existing section | Insert new subsection | Create new topic file
- TOC update: Required | Not required
- TOC file (if required): <repo-relative path>
- Notes: <constraints/ambiguity>
```

Repeat for all findings; list breaking changes first.

## Quality checks

- Every finding has exactly one primary target path.
- Paths are repository-local (no docs portal URLs).
- `toc.yml` impact is explicit for each finding.
- Ambiguities are called out with concrete follow-up questions.
