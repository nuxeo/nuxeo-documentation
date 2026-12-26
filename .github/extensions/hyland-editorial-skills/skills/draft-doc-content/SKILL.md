---
name: draft-doc-content
description: 'Generate repository-ready Markdown updates from triage findings and repository section map. Produces edits suitable for committing in nuxeo-documentation (including toc.yml updates when required).'
argument-hint: 'Section map from locate-doc-section + findings from checking-doc-impact'
---

# Repository Markdown Drafter

Using:
- findings from `checking-doc-impact`
- repository section map from `locate-doc-section`

produce final Markdown content edits for `nuxeo-documentation`.

This skill targets repository files directly. It does not produce DITA/XML/HTML
portal artifacts.

## When to Use

- After `locate-doc-section` returns repository targets.
- As the final drafting step before branch commit/PR creation.

## Inputs

| Input | How to provide |
|---|---|
| Section map | Full output from `locate-doc-section` |
| Findings list | Full output from `checking-doc-impact` |

## Drafting rules

- Output format is Markdown only.
- Follow existing local style and heading patterns in target files.
- Preserve factual fidelity: no invented behavior or defaults.
- Keep edits minimal and scoped to mapped findings.
- If evidence is insufficient, omit speculative statements and report a gap.

## Procedure

### 1) Prepare edit plan per finding

For each `[F#]`:
- read target file
- identify insertion/replacement point
- draft evidence-backed text
- determine if `toc.yml` update is needed

### 2) Draft/patch Markdown

Apply one of:
- update existing section
- add new subsection
- create new topic `index.md` in mapped folder

For new files, follow nearby naming and structure conventions.

### 3) Update navigation when required

If section map marks `TOC update: Required`:
- edit identified `toc.yml`
- add entry in correct position
- keep existing YAML style and indentation

### 4) Produce output contract

Return:

```md
## Draft Documentation Result

### Decision
- Updated existing files | Created new files (with reason)

### Files Changed or Created
- <repo-relative path>

### Summary of Changes
- <file>: <what changed and why>

### TOC Impact
- <toc path>: updated | not needed (reason)

### Sources Used
- <PR/branch/Jira/files reviewed>

### Open Questions
- <unverified details needing confirmation> | None

### Status
- Ready for commit: Yes | No
```

## Quality checks

- Every edit maps to at least one finding.
- All changed files are repository-local paths.
- `toc.yml` changes are included when new topics/sections require navigation.
- Markdown remains syntactically valid and consistent with nearby docs.
