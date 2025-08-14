# n8n Homestay Automation (The LXN)

A set of exportable n8n workflows for homestay operations:
- Booking intake -> Google Sheets
- Telegram notifications
- Error workflow (fallback alerts)

## Contents
- `workflows/booking_pipeline.json` — form/webhook → clean → store
- `workflows/telegram_alert.json` — send Telegram message on events
- `docs/how_to_import.md` — import & environment setup

## Quick Start
1. Open your n8n instance
2. Import each JSON in **workflows/** (top-right menu → *Import from file*)
3. Create credentials (Telegram, Google Sheets) and map nodes
4. Activate the workflows