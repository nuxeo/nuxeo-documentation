---
name: reviewing-procedures
description: "Applies Hyland guidance for documenting procedures during editorial review. Use when reviewing step-by-step tasks and procedure structure in DITA."
user-invocable: false
---

# Documenting Procedures

## Source
- Space: DocProc (Documentation Team Procedure Guide)
- Page ID: 1583776915
- URL: https://hyland.atlassian.net/wiki/spaces/DocProc/pages/1583776915/Documenting+Procedures

## Use This Skill When
- You review or draft DITA task/procedure topics.
- You need to validate or add `<shortdesc>`, `<prereq>`, and `<context>`.
- You convert legacy procedure content where intro text may be misplaced.

## Required Rules
1. Start each procedure topic with a `<shortdesc>` that states purpose/benefit.
2. Keep `<shortdesc>` to one concise paragraph, one to two complete sentences, and no more than 50 words.
3. Do not open `<shortdesc>` with phrases like "This topic describes..." or "This topic is about...".
4. If a task lacks `<shortdesc>` and intro content exists in `<context>`, move appropriate intro text into `<shortdesc>`.
5. Use `<prereq>` only for real prerequisites that must be true before steps begin.
6. Do not list obvious or baseline requirements as prerequisites for that product area.
7. Place `<prereq>` after `<shortdesc>` and before `<context>` when present.
8. In `<prereq>`, use complete sentences. Use direct text for a single paragraph; use nested block elements (`<p>`, lists) only when multiple blocks are needed.
9. Use `<context>` as a brief lead-in for steps and light task context.
10. Do not duplicate `<shortdesc>` in `<context>`, and do not let `<context>` replace a concept topic.
11. If deeper explanation is needed, add a cross-reference from `<context>` to a concept topic.

## Review and Drafting Checklist
- Confirm `<shortdesc>` exists and is within length/style constraints.
- Confirm `<prereq>` is present only when needed and contains non-obvious requirements.
- Confirm `<prereq>` placement and structure are DITA-compliant.
- Confirm `<context>` is useful, non-duplicative, and scoped appropriately.
- Confirm procedure prose remains concise and action-focused.

## Checklist
- [ ] Start each procedure with a shortdesc that states purpose or benefit.
- [ ] Keep shortdesc to one concise paragraph, one to two sentences, and no more than 50 words.
- [ ] Avoid openings like This topic describes or This topic is about.
- [ ] Add prereq only for true prerequisites, not obvious baseline requirements.
- [ ] Place prereq after shortdesc and before context.
- [ ] Use complete sentences in prereq and valid nested block elements when needed.
- [ ] Use context as a brief lead-in and do not duplicate shortdesc.
- [ ] Add a cross-reference to concept content when deeper explanation is needed.

## Related Guidance
- Procedures (style): https://hyland.atlassian.net/wiki/spaces/DocStyle/pages/170066717
- DITA shortdesc reference: https://docs.oasis-open.org/dita/dita/v1.3/os/part2-tech-content/langRef/base/shortdesc.html
