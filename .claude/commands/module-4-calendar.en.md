---
description: When the user says /module-4-calendar (assists Module 4 Lesson 4-2 Calendar with gog calendar)
nonInteractiveMode: compliant
---
## Start Here (Shortest Path)

Run **`/module-4-calendar`** in chat to load all the instructions for this lesson at once.

# Module 4: Calendar (Lesson 4-2)

The user is working on the course material "Module 4: Schedule Coordination". Use `gog calendar` (gogcli) to retrieve events, find free time, and create events. This command covers Calendar only.

## Steps

0. Check authenticated accounts with `gog auth list`, then confirm the target email address with AskUserQuestion. Work with that account's primary calendar.
1. Retrieve events for the next 7 days.

```bash
gog calendar list --account <email> --days 7
```

2. Work out free time from the retrieved events. To use the free/busy query command, check its options first with `gog calendar freebusy --help`.
3. To create an event, show the title, start, end, and location and get approval. Run the command after approval.

```bash
gog calendar create primary --account <email> \
  --summary "<title>" \
  --from "YYYY-MM-DDTHH:MM:SS+09:00" \
  --to "YYYY-MM-DDTHH:MM:SS+09:00"
```

4. Handle natural-language requests (for example, "book a 1-on-1 in an open slot next week") with the steps above and summarize the result.

## Safety Rules

- Before sending email, creating events, or changing files, show the content and get approval.
- Do not list all calendars or all email. Narrow the request to one account and a time range.

## References

- Course: `slideId=lesson-4-2` (e.g., `/en/course/module-4?slideId=lesson-4-2`)
