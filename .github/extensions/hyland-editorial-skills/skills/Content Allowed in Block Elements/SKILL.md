---
name: validating-block-content
description: "Applies Hyland guidance for content allowed in DITA block elements. Use when reviewing nested block content and mixed text, inline, and block structures."
user-invocable: false
---

# Content Allowed in Block Elements

## Source
- Space: DocProc (Documentation Team Procedure Guide)
- Page ID: 170066518
- URL: https://hyland.atlassian.net/wiki/spaces/DocProc/pages/170066518/Content+Allowed+in+Block+Elements

## Use This Skill When
- Reviewing or drafting DITA where block elements contain nested content.
- Validating allowed combinations of text data, inline elements, and block elements.

## Required Rules
1. A block element can contain text data, inline elements, or nested block elements.
2. If a block element contains root-level text data, do not also include nested block elements in that same parent element.
3. Do not mix root text nodes and child block elements in one parent block element.
4. If multiple paragraphs are needed inside a parent block element, wrap all sentence content in child block elements such as `<p>`.
5. Inline elements may be combined with text data inside a block element when no child block elements are present.

## Review and Drafting Checklist
- Check each parent block element for mixed root text plus child block elements.
- Normalize mixed content by either:
  - Keeping only text-plus-inline at root level, or
  - Converting all sentence content to child `<p>` blocks.
- Verify revised structure remains valid DITA and avoids formatting inconsistencies in output.

## Checklist
- [ ] Keep text data, inline elements, and block elements in valid combinations.
- [ ] Do not mix root text nodes and child block elements in one parent block element.
- [ ] If multiple paragraphs are needed, wrap all sentence content in child p blocks.
- [ ] Use inline elements with text only when no child block elements are present.
- [ ] Verify the revised structure remains valid DITA.
