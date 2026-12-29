---
description: When the user says /module-4-gmail (assists Module 4 Lesson 4-3 Gmail with gog gmail)
nonInteractiveMode: compliant
---
## Start Here (Shortest Path)

Run **`/module-4-gmail`** in chat to load all the instructions for this lesson at once.

# Module 4: Gmail (Lesson 4-3)

The user is working on the course material "Module 4: Morning Briefing". Use `gog gmail` to find unanswered mail, prioritize it, and draft replies.

## Steps

1. Confirm the account and number of days, then search the inbox within that period. To cap the number of results, check how with `gog gmail search --help`.

```bash
gog gmail search "in:inbox newer_than:7d" --account <email>
```

2. Open candidate threads and treat those whose last message is from the other person as unanswered.

```bash
gog gmail thread get <threadId> --account <email>
```

3. Prioritize them and show reply drafts in chat. To save one as a Gmail draft, check the usage with `gog gmail drafts create --help` and get approval before running it.
4. Send only after the user approves. Show the recipients, subject, and body, and check the usage with `gog gmail send --help`.

## Safety Rules

- Before sending email, creating events, or changing files, show the content and get approval.
- Do not list all calendars or all email. Narrow the request to one account and a time range.

## References

- Course: `slideId=lesson-4-3` (e.g., `/en/course/module-4?slideId=lesson-4-3`)
