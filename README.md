# AI Invoice Processing Automation (n8n)

A portfolio/demo project that automates invoice intake, data extraction, validation, duplicate detection, human review, error logging, and weekly expense reporting using n8n, Gmail, Google Sheets, and Google Gemini.

> **Portfolio demonstration only.** This repository is a learning/demo workflow, not a production-ready accounting or financial control system. Use synthetic invoices and a test mailbox/spreadsheet. Review extracted values before relying on them.

## Workflows

1. **INVOICE - MAIN PROCESSING** — Watches Gmail for unread messages with attachments, extracts PDF text, uses Gemini to structure invoice fields, validates the result, checks for duplicates, stores accepted invoices, and routes exceptions to the review queue.
### 1. Main Invoice Processing
![Main Invoice Processing](Screenshots-INVOICE-01-main-workflow-full.png)


2. **INVOICE - HUMAN REVIEW** — Watches updates to the Review Queue, applies the reviewer decision to the invoice record where applicable, and sends a decision notification.
3. **INVOICE - WEEKLY EXPENSE REPORT** — Aggregates processed invoices from the last seven days by JOD, USD, and EUR, saves the summaries, and emails a report.
4. **INVOICE - ERROR HANDLER** — Captures workflow failures and writes the execution/error details to the Error Logs sheet.

## Repository structure

```text
workflows/
  INVOICE - MAIN PROCESSING.json
  INVOICE - HUMAN REVIEW.json
  INVOICE - WEEKLY EXPENSE REPORT.json
  INVOICE - ERROR HANDLER.json
screenshots/       # Add your workflow and execution screenshots here
README.md
```

## Requirements

- n8n (workflow exports were created with n8n 2.44.6; importing into a different version may require node-setting adjustments)
- Gmail OAuth2 credential
- Google Sheets OAuth2 credential (and Google Sheets Trigger credential for the review workflow)
- Google Gemini API credential
- A Google spreadsheet with the tabs and columns below

## Google Sheets database

Create a spreadsheet named `INVOICE_PROCESSING_DATABASE` with these tabs:

- `Invoices`
- `Vendors`
- `Review Queue`
- `Error Logs`
- `Expense Reports`

Use the column headers from your original database/template. The workflow JSON includes the fields mapped by each Sheets node. Ensure the tab names and headers match those mappings before running.

## Import and configure

1. Import each JSON from `workflows/` into n8n.
2. In every Google Sheets node, select your own spreadsheet and the correct tab. The spreadsheet ID in these public exports is intentionally replaced with `REPLACE_WITH_GOOGLE_SHEET_ID`.
3. Re-select your own Gmail, Google Sheets, Google Sheets Trigger, and Gemini credentials. Credential bindings are intentionally removed from the public exports.
4. Replace `YOUR_EMAIL@example.com` in the Gmail nodes with your own recipient address.
5. Open the **INVOICE - MAIN PROCESSING** and **INVOICE - WEEKLY EXPENSE REPORT** workflows and verify the spreadsheet selections and email recipient before enabling them.
6. Link the Error Workflow in each workflow's settings to the imported **INVOICE - ERROR HANDLER** workflow. The instance-specific workflow ID was removed from the public files.
7. Keep workflows inactive until your own configuration is complete. These exports are intentionally set to inactive.

## Demonstrated scenarios

The project was reported by its author as tested for:

- Valid invoice extraction and processing
- Duplicate invoice detection and notification
- Invalid invoice routing to human review
- Weekly expense report generation
- Error workflow logging

Screenshots should be added to `screenshots/` as evidence. Do not include real customer invoices, personal email content, API keys, OAuth tokens, or private spreadsheet data.

## Public-repository safety
## Workflow Architecture



### 2. Human Review
![Human Review Workflow](Screenshots-17-review-workflow-full.png)

### 3. Weekly Expense Report
![Weekly Expense Report](Screenshots-12-weekly-workflow-full.png)

### 4. Error Handler
![Error Handler Workflow](Screenshots-22-error-handler-full.png)

The workflow exports have had credential bindings, personal email addresses, spreadsheet IDs and cached spreadsheet URLs, workflow-instance metadata, and Gmail webhook IDs removed or replaced. Reconnect credentials and select your own spreadsheet after importing.

## License

Add a license only if you want to explicitly grant reuse rights. Otherwise, GitHub's default is that no license is granted.
