# Telegram AI Expense Tracker

An AI-assisted expense-tracking workflow that lets a user send a Telegram voice message in Amharic and records the extracted transaction details in Google Sheets.

The workflow connects **Telegram**, **Google Gemini**, **n8n**, and **Google Sheets** to turn a voice note into a structured transaction record.

## Workflow overview

![n8n workflow overview](screenshots/workflow-overview.jpg)

## Live interaction example

A user sends a voice message and receives a transaction confirmation from the Telegram bot.

![Telegram voice-message demonstration](screenshots/telegram-demo.jpg)

## Recorded results

The spreadsheet screenshot is redacted for privacy. Real transaction records and user identifiers should never be exposed in a public portfolio.

![Redacted Google Sheets results](screenshots/google-sheets-results-redacted.jpg)

## How it works

1. A user sends a voice message to the Telegram bot.
2. n8n retrieves the Telegram voice file.
3. Google Gemini transcribes the recording.
4. A second Gemini step extracts transaction details as JSON.
5. A JavaScript Code node validates and normalizes the extracted data.
6. Google Sheets appends a transaction row.
7. Telegram sends a confirmation message.

See [the node-by-node workflow explanation](docs/workflow-explanation.md) for the role of each node.

## Extracted transaction fields

The AI extraction prompt requests:

- `transaction_type` — expense or income
- `amount` — numeric transaction amount
- `currency` — uses ETB for Ethiopian birr when appropriate
- `category` — for example, Food, Transport, Education, or Shopping
- `bank` — bank name when mentioned
- `description` — short transaction description
- `date` — only when explicitly stated

The current Google Sheets mapping stores a timestamp, transaction date, amount, currency, bank, reason/description, transcription text, and Telegram user ID.

## Technology stack

- **n8n** — workflow automation and orchestration
- **Telegram Bot API** — voice-message input and confirmation
- **Google Gemini** — audio transcription and structured information extraction
- **JavaScript** — validation and normalization
- **Google Sheets** — transaction storage

## Repository contents

```text
telegram-ai-expense-tracker/
├── README.md
├── workflow/
│   └── voice-expense-tracker.json
├── docs/
│   ├── architecture.md
│   └── workflow-explanation.md
└── screenshots/
    ├── workflow-overview.jpg
    ├── telegram-demo.jpg
    └── google-sheets-results-redacted.jpg
```

## Setup overview

This repository contains a sanitized workflow template. It does not include API keys, OAuth tokens, or connected account credentials.

1. Run n8n and import `workflow/voice-expense-tracker.json`.
2. Create or select your own Telegram, Google Gemini, and Google Sheets credentials in n8n.
3. Create a Google Sheet with columns matching the workflow's mapping.
4. Replace `YOUR_GOOGLE_SHEET_ID` in the Google Sheets node with your spreadsheet ID, or select the spreadsheet through the n8n editor.
5. Review the Telegram trigger, Gemini model selections, and node configuration for your installed n8n version.
6. Test with a non-sensitive sample voice message before using real financial data.

The imported workflow is inactive by default. Configure credentials and the spreadsheet before activating it.

## Privacy and security

- Never commit API keys, bot tokens, OAuth credentials, private spreadsheet IDs, or real financial records.
- The current workflow maps the Telegram user's numeric ID into the Google Sheet. Tell users about this data collection and restrict access to the spreadsheet.
- Use test transactions when demonstrating the project publicly. Do not expose real voice recordings, account details, or financial history in screenshots.
- The published workflow JSON has had credential references, instance-specific metadata, pinned execution data, and the original spreadsheet identifier removed or replaced.

## Project status

This repository presents the existing Telegram AI Expense Tracker workflow as a portfolio project. The exported workflow is provided as a configurable template; successful execution depends on the user's n8n environment, connected credentials, model availability, and Google Sheets configuration.

## License

No license has been added yet. All rights reserved by default unless a license is selected and committed.
