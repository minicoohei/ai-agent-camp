---
description: When the user says /module-4-google-auth (assists Google authentication and Gmail/Calendar checks in Module 4 Lesson 4-1)
nonInteractiveMode: incompatible
---
## Start Here (Shortest Path)

Run **`/module-4-google-auth`** in chat to load all the instructions for this lesson at once.

# Module 4: Google Authentication Test (Lesson 4-1)

The user is working on the course material "Module 4: Authentication Test". Run `gog` (gogcli) yourself and report the results. The user does not need to type in a terminal.

## Steps

1. Check authentication with `gog auth list`. If not authenticated, finish **`/module-4-gcp-quick`** first.

```bash
gog auth list
```

2. Check that the inbox can be retrieved.

```bash
gog gmail search "in:inbox newer_than:1d" --account <email>
```

3. Check that events can be retrieved.

```bash
gog calendar list --account <email> --days 1
```

4. Report success or failure and the counts. On failure, compare with the OAuth settings in `lesson-4-1-gcp-appendix`.

## Safety Rules

- Before sending email, creating events, or changing files, show the content and get approval.
- Do not list all calendars or all email. Narrow the request to one account and a time range.

## References

- Course: `slideId=lesson-4-1-auth` (e.g., `/en/course/module-4?slideId=lesson-4-1-auth`)
