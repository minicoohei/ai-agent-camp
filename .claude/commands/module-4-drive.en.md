---
description: When the user says /module-4-drive (assists Module 4 Lesson 4-4 Google Drive with gog drive)
nonInteractiveMode: compliant
---
## Start Here (Shortest Path)

Run **`/module-4-drive`** in chat to load all the instructions for this lesson at once.

# Module 4: Drive (Lesson 4-4)

The user is working on the course material "Module 4: File Management". Use `gog drive` to list, upload, download, and export files.

## Steps

1. Confirm the target account and list a limited number of files.

```bash
gog drive ls --account <email> --max 10
gog drive ls --account <email> --query "name contains 'minutes'"
```

2. Before downloading or exporting, show the destination and get approval.

```bash
gog drive download <fileId> --account <email> --format xlsx --out ./downloads/sheet.xlsx
```

3. Before uploading, show the file and the destination folder and get approval.

```bash
gog drive upload <localPath> --account <email> --parent <folderId>
```

4. For sharing or deleting, check the command with `gog drive --help` and get approval before running it.
5. Summarize the saved path, permissions, and sharing scope.

## Safety Rules

- Before sending email, creating events, or changing files, show the content and get approval.
- Do not list all calendars or all email. Narrow the request to one account and a time range.

## References

- Course: `slideId=lesson-4-4` (e.g., `/en/course/module-4?slideId=lesson-4-4`)
