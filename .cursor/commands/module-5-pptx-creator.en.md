---
description: When the user says /module-5-pptx-creator (assists PPTX generation with pptx-creator in Module 5)
nonInteractiveMode: compliant
---
## Start Here (Shortest Path)

Run **`/module-5-pptx-creator`** in chat to load all the instructions for this lesson at once.

# Module 5: pptx-creator

The user is working on the course material "Module 5: PPTX Generation". Use the pptx-creator skill (`pptx_creator.py`) to build an outline from a topic and create the PPTX. If `GEMINI_API_KEY` is not set, point the user to `/setup-api-key`.

## Steps

1. Confirm the topic, template (`simple` / `standard`), number of slides, audience, and language (`ja` / `en`) to match the exercise.
2. Check the outline first with `--dry-run`. The topic is sent to the Gemini API.

```bash
python skills/pptx-creator/scripts/pptx_creator.py --topic "<topic>" --template simple --slides 8 --audience business --language en --dry-run --save-outline output/slides/outline.yaml
```

3. Show the outline, get approval, then generate the PPTX.

```bash
python skills/pptx-creator/scripts/pptx_creator.py --outline output/slides/outline.yaml --template simple -o output/slides/deck.pptx
```

4. Report the output path.

## Safety Rules

- Before sending email, creating events, or changing files, show the content and get approval.
- Keep the source PPTX and write the output under a new name.

## References

- Course: `/en/course/module-5?slideId=creator-details` or `slideId=exercise-3`
- Skill: `.claude/skills/pptx-creator/` SKILL.md
