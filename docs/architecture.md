# System Architecture

## High-level data flow

```mermaid
flowchart TD
    A[Telegram voice message] --> B[Telegram Trigger]
    B --> C[Get a file]
    C --> D[Gemini transcription]
    D --> E[Gemini transaction extraction]
    E --> F[JavaScript validation and normalization]
    F --> G[Google Sheets append]
    G --> H[Telegram confirmation]
```

## Components and responsibilities

| Component | Responsibility |
|---|---|
| Telegram Trigger | Receives an incoming Telegram update. |
| Get a file | Retrieves the voice file referenced by the Telegram update. |
| Transcribe a recording | Uses Google Gemini to produce transcription text from the audio. |
| Message a model | Extracts transaction fields from the transcription as structured JSON. |
| Code in JavaScript | Parses, validates, and normalizes the model output. |
| Append row in sheet | Writes transaction information to Google Sheets. |
| Send a text message | Sends a transaction confirmation through Telegram. |

## Data contract requested from the extraction model

```json
{
  "transaction_type": "expense | income",
  "amount": 0,
  "currency": "ETB",
  "category": "",
  "bank": "",
  "description": "",
  "date": ""
}
```

The model prompt asks for an empty string when a non-amount field is unknown and `null` when the amount is not stated. The actual output should be checked before relying on it for financial records.

## Storage mapping in the exported workflow

The current Google Sheets node maps:

- Timestamp
- Transaction Date
- Amount
- Currency
- Bank
- Reason (description)
- Original Amharic Text (the transcription text)
- Telegram User ID

Although the extraction prompt also requests `transaction_type` and `category`, those fields are not included in the current Sheets column mapping.

## Important implementation note

The exported workflow contains a JavaScript validation node, but the Google Sheets expressions in the export reference the original Gemini model output directly. Therefore, the published JSON documents the existing workflow as exported; it should not be interpreted as proof that the validation node gates every value written to storage.
