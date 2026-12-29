---
description: When the user says /module-4-gcp-appendix (assists Module 4 GCP console steps with a checklist)
nonInteractiveMode: incompatible
---
## Start Here (Shortest Path)

Run **`/module-4-gcp-appendix`** in chat to load all the instructions for this lesson at once.

# Module 4: Running GCP Yourself (Appendix)

The user is working on the course material "Module 4: For those who want to run GCP themselves" (`slideId=lesson-4-1-gcp-appendix`). The user operates Google Cloud Console in the browser. Support them with a checklist for each step, troubleshooting, and short explanations of terms.

## Steps

1. **Project and APIs**: Confirm the project exists and the Gmail, Calendar, Drive, Sheets, and Google Docs APIs are enabled.
2. **Billing**: Confirm a billing account is linked to the project.
3. **OAuth client**: Confirm that they chose "Create credentials", then OAuth client ID, created it as **External** / **Desktop app**, and downloaded the JSON.
4. **OAuth consent screen**: Confirm the required Branding fields are filled in and their own Google account is added under **Test users**.

**Troubleshooting**

- If the wizard asks for the consent screen first, finish Branding in step 4 and return to step 3.
- Keep the downloaded JSON out of Git. Reference it through `.env` or Credential Manager.

## Safety Rules

- Before sending email, creating events, or changing files, show the content and get approval.

## References

- Course: `slideId=lesson-4-1-gcp-appendix` (e.g., `/en/course/module-4?slideId=lesson-4-1-gcp-appendix`)
