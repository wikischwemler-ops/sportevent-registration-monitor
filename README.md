# SportEvent Registration Monitor

Watches the registration pages of sports events and sends a Telegram message as soon as a registration opens or its status changes. GitHub Actions checks the events every hour, a dashboard shows the latest state.

![Dashboard with status, dates and next check per event](docs/images/dashboard.png)

*Picture with invented events.*

## Key points

- Detects open, few places left, waiting list, sold out and announced dates
- Checks only events that are currently due
- Dashboard on GitHub Pages, with search and filter
- Summary by Telegram after every run

## Start

Enter the events in `events.json`, choose **GitHub Actions** as the source under **Settings > Pages**, and create the secrets `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` for Telegram.

Locally: `docker compose up --build`, then `http://localhost:8000/`.

Event format, process and Telegram: [manual (German)](docs/handbuch.md).
