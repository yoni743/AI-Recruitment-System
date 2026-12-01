# AI-Powered Automated Recruitment and Candidate Evaluation System

This repository contains a sanitized project-thesis PDF and an n8n workflow export.

## Files

- `AI-Recruitment-Workflow-SANITIZED.json` — n8n workflow export with credential references and account-specific identifiers removed or replaced with placeholders.
- `AI-Recruitment-Thesis-SANITIZED.pdf` — thesis copy with the original identifying cover, declaration, and acknowledgments pages replaced by a generic cover page.

## Workflow overview

The workflow demonstrates an automated recruitment pipeline using a form submission, CV storage and extraction, Airtable-based job/applicant data, AI-assisted candidate scoring, shortlist/rejection routing, questionnaire generation, email communication, and interview scheduling.

## Import and configure

1. Import the JSON file into n8n.
2. Reconnect the required services using your own n8n credentials (for example, OpenAI, Airtable, Google Drive, email, and Google Calendar).
3. Replace placeholder Airtable resource IDs and calendar details with resources you own.
4. Review all nodes and test with dummy candidate data before enabling the workflow.

The sanitized workflow is a portfolio/reference export. It is **not ready to run immediately** because credential references and account-specific resource identifiers have intentionally been removed.

## Privacy and responsible use

- Do not commit API keys, passwords, OAuth tokens, live webhook URLs, real applicant CVs, or applicant contact information.
- Use synthetic candidate data for demonstrations.
- Keep human review in the recruitment decision process. AI-generated scores should not be the sole basis for hiring or rejection.
