# n8n-workflows

Automation workflows built in n8n: AI campaign report summariser (Claude API + Google Sheets + Gmail) and a daily weather email.

## Campaign report summariser
Turns raw marketing campaign data into a short written summary and emails it.
- **Trigger:** webhook (form submission) or manual run
- **Google Sheets:** reads campaign data
- **Edit Fields:** calculates CTR, CPC and conversion rate
- **Aggregate:** combines all rows into one dataset
- **Anthropic (Claude):** writes a plain-language summary for a non-technical manager
- **Gmail:** sends the summary by email

## Varna weather test
Sends a daily weather email for Varna, Bulgaria.
- **Schedule Trigger:** runs daily
- **HTTP Request:** gets the forecast from the Open-Meteo API
- **Gmail:** emails the result

## How to use
1. In n8n: create a new workflow → **⋯** → **Import from File** → choose a JSON file.
2. Reconnect credentials (Gmail, Google Sheets, Anthropic API key) in each node.
3. Replace the placeholders `YOUR_SHEET_ID` and `your-email@example.com` with your own values.
