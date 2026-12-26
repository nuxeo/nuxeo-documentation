---
name: reviewing-gunning-fog-index
description: "Applies Gunning-Fog readability guidance during editorial review. Use when checking sentence complexity and readability metrics."
user-invocable: false
---

# GunningFog

## Source
- Rule file: GunningFog.yml
- URL: https://en.wikipedia.org/wiki/Gunning_fog_index

## Use This Skill When
- Mapping Vale GunningFog.yml findings to editorial review actions.
- Reviewing drafts for readability complexity.

## Procedure
1. Calculate or review the reported Gunning-Fog index for the text segment.
2. Treat values greater than 10 as error-level findings.
3. Reduce sentence length and complex-word density, then recheck the score.

## Checklist
- [ ] Target Gunning-Fog index below 10.
- [ ] Treat index greater than 10 as an error.
- [ ] Shorten long sentences.
- [ ] Replace unnecessarily complex words where simpler options preserve accuracy.
- [ ] Re-evaluate after edits to verify the metric drops below threshold.
