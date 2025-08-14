# How to Import into n8n

1. Go to **Workflows → Import from file**.
2. Choose the JSON file from `workflows/`.
3. Create or select credentials for:
   - Telegram (Bot Token)
   - Google Sheets (Service Account or OAuth2)
4. Replace placeholder IDs and sheet names in nodes.
5. Press **Activate** (top-right).

> Production tip: Turn on **Error Workflow** in Settings and point it to a simple Telegram/email notifier.