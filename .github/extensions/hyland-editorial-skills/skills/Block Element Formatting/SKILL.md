---
name: validating-block-element-formatting
description: "Applies Hyland guidance for DITA block element formatting. Use when reviewing or drafting block-level markup for lists, callouts, images, code, and footnotes."
user-invocable: false
---

# Block Element Formatting

## Source
- Space: DocProc (Documentation Team Procedure Guide)
- Page ID: 170066259
- URL: https://hyland.atlassian.net/wiki/spaces/DocProc/pages/170066259/Block+Element+Formatting

## Use This Skill When
- Reviewing or drafting DITA content that uses paragraph-level or block-level elements.
- Choosing correct block markup for lists, callouts, images, code, and footnotes.

## Required Rules
1. Use `<p>` for normal paragraph text.
2. Use `<ul>` for bulleted lists.
3. Use `<ol>` only when numbering outside procedures is truly required; prefer task `<steps>` for procedures.
4. Use `<codeblock>` for standalone code examples; use spaces for indentation because tab characters are not respected in output.
5. Always add `xml:space="preserve"` to every `<codeblock>` element (that is, `<codeblock xml:space="preserve">`) so indentation and whitespace survive when the content is copied into the Ixiasoft CCMS.
6. Use `<fn>` for source citations or side information that should not interrupt main flow.
7. Use `<fig>` to contain images as block elements; avoid inline image placement unless truly necessary.
8. Every image must include meaningful alt text via `<alt>` for accessibility compliance.
9. Use `<note>` for callouts with only these allowed forms:
  - Caution: `<note type="caution">`
  - Note: `<note>` without type attribute
  - Tip: `<note type="tip">`
  - Do not use any other `type` values (for example, `important`, `warning`, `danger`, or `notice`).

## Review and Drafting Checklist
- Validate each block element choice against content intent.
- Validate note typing: allow only caution, tip, or generic note (no type attribute).
- Validate image handling: figure container, placement, and alt text.
- Validate code examples use `<codeblock xml:space="preserve">` and space indentation.

## Checklist
- [ ] Use p for normal paragraph text.
- [ ] Use ul for bulleted lists.
- [ ] Use ol only when numbering outside procedures is truly required.
- [ ] Use codeblock for standalone code examples and spaces for indentation.
- [ ] Add xml:space="preserve" to every codeblock element.
- [ ] Use fn for citations or side information that should not interrupt the main flow.
- [ ] Use fig to contain images and include meaningful alt text.
- [ ] Use note with only allowed types: caution, tip, or generic note without a type attribute.
