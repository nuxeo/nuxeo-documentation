# Quick Start: Hyland Editorial Skills

Get started with 50+ editorial skills in 5 minutes.

## 🚀 Quick Setup

### For Local Development (VS Code)

```bash
# 1. Skills are already in your repository
cd nuxeo-documentation

# 2. Open in VS Code
code .

# 3. Open Copilot Panel
Ctrl+Shift+I (Windows/Linux) or Cmd+Shift+I (Mac)

# 4. Ask Copilot to use skills
"Review this documentation against the capitalization skill"
"Apply the documenting-procedures skill to these steps"
```

### For Automated Reviews (GitHub)

```bash
# 1. Skills are already configured
# 2. Create a Pull Request with documentation changes
# 3. GitHub Actions automatically:
#    - Loads the editorial skills
#    - Posts a comment with available skills
#    - Provides guidance for reviewers

# 4. Reviewers can reference skills when requesting changes
```

## 📚 Available Skills (Sample)

### Most Common

```
✓ capitalization           - Fix UI label capitalization
✓ documenting-procedures   - Write step-by-step tasks
✓ punctuation              - Correct punctuation usage
✓ word-choice              - Choose appropriate terms
✓ formatting               - Format content consistently
✓ lists                    - Structure bulleted lists
✓ tables                   - Design clear tables
✓ examples                 - Write effective examples
```

### Specialized

```
✓ adding-alt-text          - Write image descriptions
✓ cals-tables-only         - Use CALS format
✓ keyboard-shortcuts       - Document shortcuts
✓ ai-messaging             - Write AI-related content
✓ licensing                - Add license statements
✓ gunning-fog-index        - Check readability
```

## 💡 Usage Examples

### Example 1: Review Procedure Steps

**Question for Copilot:**
```
I have this procedure. Can you apply the following skills:
- documenting-procedures
- general-style-for-steps
- steps-with-observable-results

Steps:
1. Click the Save button.
2. ...
```

**Copilot will:**
- Check step structure against skill guidance
- Provide specific improvements
- Reference checklist items

### Example 2: Validate Terminology

**Question for Copilot:**
```
Using the capitalization and select skills, 
review these labels:
- "click here"
- "press OK"
- "deselect all"
```

**Copilot will:**
- Apply both skills to your text
- Suggest correct terminology
- Explain why changes are needed

### Example 3: Check Alt Text

**Question for Copilot:**
```
Apply the adding-alt-text skill. Here's my image alt text:
"Screenshot of the user interface showing buttons"

Does this follow Hyland guidance?
```

**Copilot will:**
- Evaluate against checklist
- Suggest improvements
- Provide example revisions

## 🔍 Find Skills by Category

### Writing & Language
- `be-concise` - Remove wordiness
- `be-specific` - Be precise
- `word-choice` - Choose right terms
- `tone-and-formality` - Appropriate tone
- `parallel-structure` - Consistent grammar

### Documentation
- `documenting-procedures` - Task instructions
- `documenting-errors` - Error messages
- `examples` - Sample content
- `definitions` - Glossary items
- `long-procedures` - Lengthy tasks

### Formatting
- `capitalization` - Caps and lowercase
- `punctuation` - Correct punctuation
- `formatting` - Visual consistency
- `lists` - Bullet points
- `tables` - Table design

### UI & Reference
- `click-language` - Mouse actions
- `keyboard-shortcuts` - Key combinations
- `options-and-fields` - UI elements
- `dialog-boxes-and-windows` - Window reference
- `capitalization` - UI labels

### Accessibility
- `adding-alt-text` - Image descriptions
- `general-recommendations` - Best practices
- `include-all-available-platforms` - Cross-platform

## 📋 Workflow: PR Review

When you submit a documentation PR:

```
1. Create PR with documentation changes
   ↓
2. GitHub Actions runs automatically
   ↓
3. Editorial Review workflow posts:
   "50+ skills available for this review"
   ↓
4. Reviewers reference skills:
   "Per the capitalization skill, this should be..."
   ↓
5. Authors apply changes using Copilot
   ↓
6. Update PR with improvements
```

## ⚡ Common Questions

### How do I use skills in Copilot?

Simply mention the skill name in your request:

```
"Using the [skill-name] skill, review..."
"Apply the [skill-name] to..."
"Does this follow the [skill-name]?"
```

### Where are the skills stored?

```
.github/extensions/hyland-editorial-skills/skills/
├── Adding Alt Text/
├── Capitalization/
├── Documenting Procedures/
└── ... (130+ more)
```

### Can I customize skills?

Yes! Edit any `SKILL.md` file to customize for your team:

```
.github/extensions/hyland-editorial-skills/skills/[Skill Name]/SKILL.md
```

Then commit and push changes.

### How do I add new skills?

1. Create new directory: `.github/extensions/hyland-editorial-skills/skills/[Name]/`
2. Create `SKILL.md` file (copy format from existing skill)
3. Update `extension.json` to register skill
4. Test with Copilot or workflow

### Which skill should I use?

**Check the category:**
- Document structure? → `organization`, `heading-level-recommendations`
- Writing style? → `be-concise`, `be-specific`, `tone-and-formality`
- Terminology? → `word-choice`, `capitalization`, `click-language`
- Procedures? → `documenting-procedures`, `general-style-for-steps`
- Formatting? → `lists`, `tables`, `formatting`, `punctuation`

## 🔗 Resources

| Resource | Location |
|----------|----------|
| **Extension Config** | `.github/extensions/hyland-editorial-skills/extension.json` |
| **Configuration Guide** | `.github/extensions/hyland-editorial-skills/CONFIGURATION.md` |
| **Extension Readme** | `.github/extensions/hyland-editorial-skills/README.md` |
| **Workflow** | `.github/workflows/editorial-review.yml` |
| **Skills Directory** | `.github/extensions/hyland-editorial-skills/skills/` |

## 📞 Support

**Need help?**
1. Check the skill's `SKILL.md` file for detailed guidance
2. Review [CONFIGURATION.md](./CONFIGURATION.md) for setup help
3. See individual skill checklists for specific requirements

---

**Start using skills now!** Open Copilot and ask:

```
"What editorial skills are available? Give me a few examples."
```

Then try one:

```
"Apply the [skill-name] skill to this content..."
```

**Happy documenting!** 📝
