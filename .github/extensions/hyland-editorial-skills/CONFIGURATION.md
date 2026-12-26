# Hyland Editorial Skills Configuration Guide

## Overview

This guide explains how to configure and use the Hyland Editorial Skills extension in the nuxeo-documentation repository.

## Directory Structure

```
.github/
├── extensions/
│   └── hyland-editorial-skills/
│       ├── extension.json              # Extension manifest
│       ├── README.md                   # Extension documentation
│       ├── CONFIGURATION.md            # This file
│       └── skills/                     # 135+ editorial skills
│           ├── Adding Alt Text/
│           ├── Acronyms/
│           ├── Capitalization/
│           └── ... (132+ more)
└── workflows/
    └── editorial-review.yml            # GitHub Actions workflow
```

## Option 1: Copilot Agent Extension

### Setting Up in VS Code

1. **Load the Extension**
   - Open VS Code with Copilot SDK
   - Navigate to Copilot Settings
   - Add to `agent.extensions`:
   ```json
   {
     "copilot.agents.extensions": [
       "./.github/extensions/hyland-editorial-skills"
     ]
   }
   ```

2. **Verify Extension Loading**
   - Open Copilot Panel (Ctrl+Shift+I / Cmd+Shift+I)
   - Type: "List available skills"
   - Confirm you see 50+ skills listed

3. **Using Skills**
   - Ask Copilot: "Review this documentation against the capitalization skill"
   - Ask Copilot: "Apply the documenting-procedures skill to check these steps"
   - Ask Copilot: "Validate alt text using the adding-alt-text skill"

### Extension Features

- **Offline availability**: Skills are stored locally
- **No external dependencies**: Self-contained skill definitions
- **Quick invocation**: Skills referenced by ID or name
- **Skill categories**: Organized by type for easy discovery
- **Markdown-based**: Easy to maintain and update

### Skill Invocation Examples

```
"Use the capitalization skill to review this heading"
→ Copilot applies rules from: skills/Capitalization/SKILL.md

"Check these steps against documenting-procedures skill"
→ Copilot applies rules from: skills/Documenting Procedures/SKILL.md

"Apply all UI terminology skills to this section"
→ Copilot applies multiple related skills for comprehensive review
```

## Option 2: GitHub Actions Workflow

### Automatic PR Review

The `editorial-review.yml` workflow automatically:

1. **Detects Changes**: Identifies documentation files in PRs
2. **Loads Skills**: Makes 50+ skills available for review
3. **Generates Comments**: Posts review guidance on PRs
4. **Creates Summary**: Workflow summary with available skills

### Workflow Triggers

The workflow runs on:
- `pull_request` (opened, synchronize, reopened)
- Changes to: `**/*.md`, `**/*.dita`, `**/*.html`
- Excludes: `.github/`, `node_modules/`

### Example Workflow Comment

When a PR is opened, you'll see:

```
## 📝 Editorial Review - Hyland Skills Analysis

### Summary
- **Skills Available**: 50+
- **Skills Applied**: Documentation quality check
- **Status**: ✅ Ready for review

### Available Editorial Skills
This PR has been analyzed using the Hyland Editorial Skills extension...
```

### Customizing the Workflow

**Edit** `.github/workflows/editorial-review.yml`:

```yaml
# Change trigger paths
on:
  pull_request:
    paths:
      - '**/*.md'           # Include Markdown
      - '**/*.rst'          # Include reStructuredText
      - '!**/CHANGELOG.md'  # Exclude specific files

# Modify job behavior
env:
  SKILLS_PATH: .github/extensions/hyland-editorial-skills
  REVIEW_MODE: comprehensive  # or 'quick', 'full'
```

## Skill Categories

### 1. Accessibility (1 skill)
- `adding-alt-text`: Alt text for images

### 2. Best Practice (1 skill)
- `general-recommendations`: Overall editorial guidance

### 3. Content (2 skills)
- `examples`: Example content and phrasing
- `include-frame-of-reference`: Context framing

### 4. Formatting (10+ skills)
- `capitalization`, `formatting`, `footnotes`, `lists`, `tables`, `punctuation`, etc.

### 5. Language (5+ skills)
- `archaic-language`, `etc-language`, `imprecise-language`, `vague-language`, `deselect-language`

### 6. Legal (1 skill)
- `licensing`: Licensing statements

### 7. Messaging (1 skill)
- `ai-messaging`: AI-related messaging

### 8. Procedures (12+ skills)
- `documenting-procedures`, `long-procedures`, `multiple-step-procedures`, `final-steps`, etc.

### 9. Readability (1 skill)
- `gunning-fog-index`: Readability metrics

### 10. Scope (3 skills)
- `do-not-document`, `include-all-available-platforms`, `undocumented-modules`

### 11. Structure (4+ skills)
- `cross-references`, `definitions`, `heading-level-recommendations`, `organization`

### 12. Terminology (15+ skills)
- `click-language`, `enter-language`, `press-language`, `select-language`, `word-choice`, `technical-terminology`, etc.

### 13. UI Reference (5+ skills)
- `dialog-boxes-and-windows`, `keyboard-shortcuts`, `options-and-fields`, `user-interface`

### 14. Visuals (2 skills)
- `graphics-and-screenshots`, `screenshot-quick-reference-guide`

### 15. Writing (5+ skills)
- `be-concise`, `be-specific`, `parallel-structure`, `tone-and-formality`, `write-literally`

## Integration Examples

### Example 1: Review a New Procedure

**Local (VS Code Copilot)**
```
"Review this procedure against:
- documenting-procedures skill
- general-style-for-steps skill
- steps-with-observable-results skill"
```

**Automated (GitHub Actions)**
- Workflow automatically detects procedure changes
- Posts available skills in PR comment
- Reviewers reference skills when requesting changes

### Example 2: Alt Text Validation

**Local**
```
"Apply the adding-alt-text skill to verify 
all images have appropriate descriptions"
```

**Automated**
- Workflow runs on file changes
- Suggests skill usage in PR comments
- Reviewers can follow up with specific guidance

### Example 3: Terminology Review

**Local**
```
"Check these field names against:
- capitalization skill
- ui-label-punctuation skill
- options-and-fields skill"
```

## Troubleshooting

### Skills Not Loading

**VS Code Copilot**
```json
// Check extension.json is valid JSON
// Verify skills path exists: .github/extensions/hyland-editorial-skills/skills/
// Restart Copilot: Cmd/Ctrl + Shift + P → "Copilot: Restart"
```

**GitHub Actions**
```bash
# Check workflow file syntax
yamllint .github/workflows/editorial-review.yml

# Verify skill files are committed
git ls-files .github/extensions/
```

### Skill Not Found

1. **Verify skill exists**: Check `extension.json` for skill ID
2. **Check skill file**: Confirm `skills/[Skill Name]/SKILL.md` exists
3. **Reload extension**: Restart Copilot or re-run workflow

### Workflow Not Triggering

1. **Check trigger conditions**: Review `on:` section in workflow
2. **Verify file changes**: PR must modify `**/*.md`, `**/*.dita`, or `**/*.html`
3. **Enable workflows**: Check repository settings allow workflows

## Best Practices

### 1. Local Development
- Use Copilot skills **during** content creation
- Apply skills **before** submitting PRs
- Reference skills in commit messages: "Applied documenting-procedures skill"

### 2. PR Review
- Mention specific skills in review comments
- Link to skill documentation for justification
- Request fixes against specific checklists

### 3. Maintenance
- Keep skill files updated with Hyland changes
- Review skill usage statistics
- Gather team feedback for improvement

### 4. Team Consistency
- Create team guidelines referencing skills
- Use skills in documentation standards
- Reference skills in style discussions

## Advanced Configuration

### Custom Skill Categories

Add to `extension.json`:
```json
{
  "customCategories": {
    "nuxeo-specific": "Nuxeo-specific documentation guidelines",
    "rest-api": "REST API documentation"
  }
}
```

### Conditional Workflow Execution

Modify `editorial-review.yml`:
```yaml
jobs:
  editorial-review:
    if: github.event.pull_request.draft == false
```

### Extended Skill Set

Add custom skills:
1. Create: `.github/extensions/hyland-editorial-skills/skills/[Name]/SKILL.md`
2. Update: `extension.json` to register new skill
3. Test: Run workflow to verify loading

## Resources

- **Extension File**: [extension.json](./extension.json)
- **Workflow File**: [.github/workflows/editorial-review.yml](../../workflows/editorial-review.yml)
- **Skills Directory**: [./skills/](./skills/)
- **Extension README**: [README.md](./README.md)

## Support

For questions about:
- **Skill content**: See individual `SKILL.md` files
- **Hyland guidance**: Visit [Hyland Technical Writing Style Guide](https://hyland.atlassian.net/wiki/spaces/DocStyle/)
- **GitHub Actions**: See [GitHub Actions Documentation](https://docs.github.com/en/actions)
- **Nuxeo docs**: See [Nuxeo Documentation](https://doc.nuxeo.com)

---

**Version**: 1.0.0
**Last Updated**: 2024
