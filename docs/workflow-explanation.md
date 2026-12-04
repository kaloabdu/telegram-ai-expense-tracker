# Workflow Walkthrough

This document explains the seven nodes in the published n8n workflow export.

## End-to-end flow

`Telegram Trigger → Get a file → Transcribe a recording → Message a model → Code in JavaScript → Append row in sheet → Send a text message`

## Node-by-node explanation

| Step | Node | Responsibility |
|---|---|---|
| 1 | Telegram Trigger | Receives incoming Telegram message updates. |
| 2 | Get a file | Retrieves the voice file referenced by the Telegram message. |
| 3 | Transcribe a recording | Uses Google Gemini audio transcription to convert the voice recording into text. |
| 4 | Message a model | Sends the transcription to Gemini and requests structured transaction data in JSON. |
| 5 | Code in JavaScript | Parses the model response and checks transaction type, amount, currency, category, and description before returning the transaction data. |
| 6 | Append row in sheet | Appends the mapped transaction details to a Google Sheets worksheet. |
| 7 | Send a text message | Sends a Telegram confirmation containing the extracted amount, currency, category, bank, and description. |

## Data requested from the AI

The extraction prompt requests these fields:

- `transaction_type`
- `amount`
- `currency`
- `category`
- `bank`
- `description`
- `date`

The prompt asks the model to use ETB for Ethiopian birr when appropriate and to leave the date empty unless the user explicitly mentions one.

## Data destination

The current sheet mapping includes:

- Timestamp
- Transaction Date
- Amount
- Currency
- Bank
- Reason
- Original Amharic Text (the transcription text)
- Telegram User ID

The Telegram user ID is personal data. The published workflow template does not contain a real user ID, but anyone deploying it should disclose this collection and restrict spreadsheet access.

## Important configuration notes

- The workflow export is a template, not a ready-connected deployment.
- Configure your own Telegram, Gemini, and Google Sheets credentials after importing.
- Select your own spreadsheet and review its column mapping.
- Confirm that the configured Gemini models are available in your n8n integration.
- The export is inactive by default. Test with non-sensitive sample data before activation.

This walkthrough describes the exported workflow configuration. It does not claim that a fresh installation has been tested in every environment.
