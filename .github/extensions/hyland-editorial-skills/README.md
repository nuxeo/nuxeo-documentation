# Hyland Editorial Skills Extension

A comprehensive collection of Hyland Technical Writing Style Guide skills for automated documentation review and editorial validation in Nuxeo documentation projects.

## Overview

This extension provides 50+ reusable skills based on Hyland's industry-leading technical writing standards. Each skill covers specific aspects of documentation quality, from terminology and formatting to procedures and accessibility.

## Skills Organization

Skills are organized into 15 categories:

- **Accessibility**: Alt text and inclusive documentation
- **Best Practice**: General editorial recommendations
- **Content**: Content structure and presentation
- **Formatting**: Visual presentation and layout
- **Language**: Language usage and conventions
- **Legal**: Licensing and proprietary information
- **Messaging**: AI and marketing messaging
- **Procedures**: Task documentation and instructions
- **Readability**: Gunning-Fog and comprehension metrics
- **Scope**: Documentation boundaries and coverage
- **Structure**: Document organization and hierarchy
- **Terminology**: Word choice and terminology
- **UI Reference**: UI interaction terms and labels
- **Visuals**: Graphics, screenshots, and images
- **Writing**: Grammar, style, and writing conventions

## Usage

### As a Copilot Agent Extension

The extension can be loaded in VS Code's Copilot environment:

```json
{
  "agent.extensions": [
    "hyland-editorial-skills"
  ]
}
```

### In GitHub Actions

Skills are referenced in the automated editorial review workflow:

```yaml
- name: Run Hyland Editorial Skills Review
  uses: ./.github/workflows/editorial-review.yml
```

### Individual Skill Usage

Each skill has:
- A unique ID (e.g., `adding-alt-text`)
- A description of when to use it
- Specific guidance and checklists
- Hyland resource references

## Skill Files

All skill files are located in `./skills/` with the following structure:

```
skills/
├── Adding Alt Text/
│   └── SKILL.md
├── Acronyms/
│   └── SKILL.md
├── AI Messaging/
│   └── SKILL.md
└── ... (130+ more skills)
```

Each `SKILL.md` file contains:
- Metadata (name, description, user-invocable flag)
- Hyland resource references
- When to use the skill
- Step-by-step procedure
- Checklists for validation

## Integration with Nuxeo Documentation

### Editorial Review Workflow

The `editorial-review.yml` GitHub Actions workflow uses these skills to:

1. Automatically review PR changes against Hyland guidelines
2. Flag violations and provide specific guidance
3. Generate detailed review comments with citations
4. Create review summaries for documentation maintainers

### Local Development

To use skills during local development:

```bash
# In VS Code with Copilot SDK
# Load the extension and invoke skills by name:
# - "adding-alt-text"
# - "capitalization"
# - "documenting-procedures"
# etc.
```

## Contributing

To add new skills:

1. Create a new directory under `skills/` with the skill name
2. Add a `SKILL.md` file following the template
3. Update `extension.json` to register the new skill
4. Test with the editorial review workflow

## References

- **Hyland Technical Writing Style Guide**: https://hyland.atlassian.net/wiki/spaces/DocStyle/
- **Nuxeo Documentation**: https://github.com/nuxeo/nuxeo-documentation
- **GitHub Actions**: https://docs.github.com/en/actions

## License

© Hyland Software. Used with permission for Nuxeo documentation projects.

Nuxeo documentation is licensed under CC-BY-ND.

## Version

**1.0.0** - Initial release with 50+ Hyland Editorial Skills
