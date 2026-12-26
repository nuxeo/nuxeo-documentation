---
name: enforcing-cals-tables-only
description: "Enforces CALS table usage in DITA. Use when reviewing or drafting tables to require <table> (CALS) and prohibit <simpletable>."
user-invocable: false
---

# CALS Tables Only

## Purpose
Enforce a single table model across documentation by requiring CALS tables (`<table>`) and prohibiting simple tables (`<simpletable>`).

## Source
- Team convention: CALS tables are required for all DITA table content in this repository.
- This skill operationalizes that convention for editorial review and drafting.

## Use This Skill When
- Reviewing any DITA topic that includes table markup.
- Drafting new DITA content that may need tabular structure.
- Revising legacy topics that still contain `<simpletable>`.

## Required Rules
1. Use `<table>` for all tabular content.
2. Do not use `<simpletable>` in any new or revised content.
3. If `<simpletable>` is found, flag it as a required structural correction.
4. Replace `<simpletable>` with equivalent CALS structure while preserving:
  - row/column meaning
  - heading semantics
  - cell text content
  - inline semantic markup inside cells
5. Keep table introductions in prose before the table when required by table-style guidance.
6. Do not perform unrelated rewrites while converting table markup.

## Conversion Guidance
When converting from `<simpletable>` to CALS:
1. Map the table title/intro text without changing meaning.
2. Create `<table>` with `<tgroup cols="N">` where `N` is the original column count.
3. Convert header rows to `<thead><row><entry>...</entry></row></thead>`.
4. Convert body rows to `<tbody><row><entry>...</entry></row></tbody>`.
5. Preserve inline semantics (`<codeph>`, `<uicontrol>`, `<filepath>`, `<xref>`, and so on) inside `<entry>`.
6. Validate resulting markup is well-formed DITA and structurally consistent.

## Review and Drafting Checklist
- Detect any use of `<simpletable>`.
- Require conversion to `<table>` before finalizing output.
- Confirm equivalent content and semantics after conversion.
- Confirm no unrelated text changes were introduced.
- Confirm final table markup is valid DITA.

## Checklist
- [ ] All tables use `<table>` (CALS).
- [ ] No `<simpletable>` elements remain.
- [ ] Header and body rows are represented with CALS structure.
- [ ] Cell content semantics are preserved during conversion.
- [ ] Table conversion edits are minimal and scoped.
- [ ] Final table markup is well-formed and DITA-compliant.
