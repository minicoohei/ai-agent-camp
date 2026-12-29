---
description: When the user says /module-5-pptx-converter (assists template conversion with pptx-converter in Module 5)
nonInteractiveMode: compliant
---
## Start Here (Shortest Path)

Run **`/module-5-pptx-converter`** in chat to load all the instructions for this lesson at once.

# Module 5: pptx-converter

The user is working on the course material "Module 5: PPTX Conversion". Use the pptx-converter skill (`pptx_converter.py`) to replace content while keeping themes, animations, and SmartArt, or to export the element list as YAML. If `GEMINI_API_KEY` is not set, point the user to `/setup-api-key`.

## Steps

1. Confirm the source PPTX and the new topic. Example: `courses/aiagent/lesson03-core/module05-pptx/practice/data/sample-presentation.pptx`.
2. The default is a one-shot `convert`. It sends the file contents to the Gemini API, so get approval before running it.

```bash
python skills/pptx-converter/scripts/pptx_converter.py convert courses/aiagent/lesson03-core/module05-pptx/practice/data/sample-presentation.pptx --topic "<new topic>" -o output/slides/converted.pptx
```

3. To check which elements can be replaced, export them to YAML with `extract`. With `--no-gemini` it stays local.

```bash
python skills/pptx-converter/scripts/pptx_converter.py extract courses/aiagent/lesson03-core/module05-pptx/practice/data/sample-presentation.pptx -o output/slides/mapping.yaml --no-gemini
```

4. Report the output path.

## Safety Rules

- Before sending email, creating events, or changing files, show the content and get approval.
- Keep the source PPTX and write the output under a new name.

## References

- Course: `/en/course/module-5?slideId=converter-details` or `slideId=exercise-2`
- Skill: `.claude/skills/pptx-converter/` SKILL.md
