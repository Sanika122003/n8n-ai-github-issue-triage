# AI-Powered GitHub Issue Triage with n8n

An n8n workflow that automatically triages new GitHub issues using OpenAI.

## What it does
Every 5 minutes the workflow:
1. Fetches open issues from this repository (GitHub REST API)
2. Skips pull requests and issues already labelled `triaged`
3. Sends each issue to OpenAI (gpt-4o-mini) for analysis
4. Validates the AI's JSON response in a JavaScript Code node
5. Adds labels (category, priority, `triaged`, optionally `needs-information`)
6. Posts an AI-generated triage report as a comment

## Tech stack
n8n (self-hosted with Docker), GitHub REST API, OpenAI API, JavaScript

## Design decisions
- **Polling instead of webhooks:** no public tunnel needed, so the local n8n instance is never exposed to the internet.
- **Duplicate prevention:** the `triaged` label stops issues being processed twice.
- **Validation:** invalid AI categories or priorities fall back to safe defaults.
- **Least privilege:** a fine-grained GitHub token limited to this one repository.

## Setup
1. Run n8n with Docker
2. Import `workflow.json` (Workflows → Import from File)
3. Create credentials for GitHub (token) and OpenAI (Header Auth)
4. Create the labels listed above in your repository
5. Publish the workflow

## Screenshots
![Workflow](canvas.jpeg)
![Triaged issue](issues-list.jpeg)
