---
description: When the user says /module-4-gas (assists Module 4 Lesson 4-6 GAS and clasp integration)
nonInteractiveMode: compliant
---
## Start Here (Shortest Path)

Run **`/module-4-gas`** in chat to load all the instructions for this lesson at once.

# Module 4: GAS / clasp (Lesson 4-6)

The user is working on the course material "Module 4: Automating Routine Work". Use the `gas-clasp-ops` skill and `clasp` to create projects, push, and deploy.

## Steps

1. Check that `clasp` is available. If the user is logged out, guide them through login.

```bash
npx -y @google/clasp --help
npx -y @google/clasp login
```

2. To create a new standalone project, check the create command with `npx -y @google/clasp --help`, show what will be created, and get approval before running it.
3. For existing projects, list them and confirm the target with a dry run.

```bash
python skills/gas-clasp-ops/scripts/clasp_ops.py --list
python skills/gas-clasp-ops/scripts/clasp_ops.py push --project <folder> --dry-run
```

4. Show the target and the changes, get approval, then push. Get separate approval for deploy.

```bash
python skills/gas-clasp-ops/scripts/clasp_ops.py push --project <folder>
python skills/gas-clasp-ops/scripts/clasp_ops.py deploy --project <folder>
```

5. Add triggers and scheduled runs step by step, following the course's final exercise.

## Safety Rules

- Before sending email, creating events, or changing files, show the content and get approval.
- Do not list all calendars or all email. Narrow the request to one account and a time range.

## References

- Course: `slideId=lesson-4-6` (e.g., `/en/course/module-4?slideId=lesson-4-6`)
- Skill: `.claude/skills/gas-clasp-ops/` SKILL.md
