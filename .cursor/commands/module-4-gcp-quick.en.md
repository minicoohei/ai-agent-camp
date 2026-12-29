---
description: When the user says /module-4-gcp-quick (assists gog authentication with your own OAuth JSON in Module 4 Lesson 4-1)
nonInteractiveMode: incompatible
---
## Start Here (Shortest Path)

Run **`/module-4-gcp-quick`** in chat to load all the instructions for this lesson at once.

# Module 4: Google Authentication with gog (Lesson 4-1)

The user is working on the course material "Google authentication (gog)" (`slideId=lesson-4-1-gcp`). Run `gog` (gogcli) yourself and report the results. The user does not need to type in a terminal.

Prerequisites: the working directory is the root of the course workspace. The OAuth client JSON is the Desktop app client the user created in Google Cloud (previous slide `lesson-4-1-gcp-appendix`). Example path: `credentials/my-google-workspace-oauth.json`.

## Steps

1. Check in order whether `gog` exists and its authentication state, then summarize.

```bash
gog --version
gog auth list
```

If `gog` is missing, install it with `brew install gogcli`. Without Homebrew, get it from https://github.com/steipete/gogcli/releases (use this URL because another repository has the same name).

2. Ask for the path of the downloaded OAuth client JSON. If there is none yet, create it with the `lesson-4-1-gcp-appendix` steps. Do not display the JSON contents.
3. Check the usage with `gog auth credentials set --help`, then register the JSON path.

```bash
gog auth credentials set --help
```

4. Confirm which Google account to use, then run this.

```bash
gog auth add <email>
```

In the browser, on the unverified app screen open "Advanced" and continue to your own app name, then review basic consent and scopes (Calendar, Gmail, Drive and so on) and allow them.

5. Confirm the account with `gog auth list`. Do not add an account that is already registered.
6. Next, use **`/module-4-google-auth`** to check Gmail and Calendar.

## Safety Rules

- Before sending email, creating events, or changing files, show the content and get approval.
- Do not list all calendars or all email. Narrow the request to one account and a time range.

## References

- Course: `slideId=lesson-4-1-gcp` (e.g., `/en/course/module-4?slideId=lesson-4-1-gcp`)
