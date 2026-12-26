---
name: validating-inline-element-formatting
description: "Applies Hyland guidance for Inline Element Formatting during editorial review. Use when reviewing inline DITA semantics for UI text, code, paths, links, and variables."
user-invocable: false
---

# Inline Element Formatting

## Source
- Space: DocProc (Documentation Team Procedure Guide)
- Page ID: 170066239
- URL: https://hyland.atlassian.net/wiki/spaces/DocProc/pages/170066239/Inline+Element+Formatting

## Use This Skill When
- You review or draft inline formatting in DITA topics.
- You need to ensure semantic inline markup for UI elements, user input, code, files, links, and trademarks.

## Required Rules
1. Use `<uicontrol>` for buttons, field names, options, keyboard shortcuts, and menu items.
2. For nested menus, use `<menucascade>` with sequential `<uicontrol>` children and no manual separators.
3. Use `<wintitle>` for dialog titles, pane titles, window titles, and page/wizard titles.
4. Use `<userinput>` for user-entered values.
5. Use `<cite>` for titles of manuals/publications.
6. Use `<codeph>` for inline code references in mixed prose.
7. Use `<filepath>` for file names, file paths, and non-clickable URLs/URIs.
8. Use `<keyword keyref="..."/>` for variableized keywords defined in key maps.
9. Use `<xref>` for cross-references; avoid overriding default generated link text unless necessary.
10. Use `<tm tmtype="reg">` and `<tm tmtype="tm">` for registered and unregistered trademarks.

## Review and Drafting Checklist
- Validate that each inline element matches its semantic purpose.
- Replace visual-only formatting with semantic inline DITA tags.
- Validate keyboard shortcuts and menu cascades follow required structure.
- Validate link strategy: cross-reference where needed, filepath for non-clickable URIs.

## Checklist
- [ ] Use uicontrol for buttons, fields, options, shortcuts, and menu items.
- [ ] Use menucascade for nested menus with sequential uicontrol children.
- [ ] Use wintitle for dialog, window, pane, and page titles.
- [ ] Use userinput for user-entered values.
- [ ] Use cite for publication/manual titles.
- [ ] Use codeph for inline code references.
- [ ] Use filepath for file names, file paths, and non-clickable URIs.
- [ ] Use keyword keyref for variableized product terms.
- [ ] Use xref for cross-references and avoid text overrides unless necessary.
- [ ] Use tm with reg/tm types for trademarks.
