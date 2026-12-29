---
description: When the user says /module-5-pptx-analyzer (assists PPTX structure analysis with pptx-analyzer in Module 5)
nonInteractiveMode: compliant
---
## Start Here (Shortest Path)

Run **`/module-5-pptx-analyzer`** in chat to load all the instructions for this lesson at once.

# Module 5: pptx-analyzer

The user is working on the course material "Module 5: PPTX Analysis". Use the pptx-analyzer skill (`analyze_pptx.py`) to analyze slides, shapes, placeholders, and text structure in a PPTX.

## Steps

1. Confirm the target PPTX. Examples: `courses/aiagent/lesson03-core/module05-pptx/practice/data/sample-presentation.pptx`, or the template `.claude/skills/pptx-creator/templates/standard/template.pptx`.
2. Run the analysis with an output directory.

```bash
python skills/pptx-analyzer/scripts/analyze_pptx.py courses/aiagent/lesson03-core/module05-pptx/practice/data/sample-presentation.pptx --output-dir output/slides/analysis
```

3. Add `--with-images` (renders slides as images; needs LibreOffice or similar) or `--with-gemini` (semantic analysis) as needed. `--with-gemini` sends the file contents to the Gemini API, so get the user's approval first.
4. Report where `*_structure.json` and `*_structure.txt` are and their key points.

## Safety Rules

- Before sending email, creating events, or changing files, show the content and get approval.
- Keep the source PPTX and write the output under a new name.

## References

- Course: `/en/course/module-5?slideId=analyzer-details` or `slideId=exercise-1`
- Skill: `.claude/skills/pptx-analyzer/` SKILL.md
