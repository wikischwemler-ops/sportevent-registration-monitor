# SportEvent Registration Monitor v0.2

Full manual. Short version: [README.md](../README.md)

Contains the dashboard, dynamic check intervals and the basis for iPhone/APNs push.

## Start
`docker compose up --build`

Dashboard: `http://localhost:8000/`
API docs: `http://localhost:8000/docs`

## Monitoring
GitHub Actions starts every hour and loads the list of events from `events.json` in the project root. The worker reads the `status.json` snapshot last published through GitHub Pages and checks only events whose `next_check_at` has been reached. New events without a previous status are checked on the next run. The next check follows the event date: more than 6 months ahead weekly, 3–6 months every 3 days, 1–3 months daily, under 30 days every 2 hours. A known opening within 48 hours, and registrations that are open or running low, are checked on the next available hourly run.

Events are maintained in `events.json`. Example:

```json
[
	{
		"id": 1,
		"name": "My running event",
		"sport": "Laufen",
		"location": "Berlin",
		"event_date": "2027-05-01",
		"official_url": "https://example.com/event",
		"registration_url": "https://example.com/register",
		"priority": "high"
	}
]
```

The persistent run data is passed on between the GitHub Actions runs through Pages. PostgreSQL and a `DATABASE_URL` secret are not required for the Actions worker. The snapshot exists only in the Pages deployment, not as a status file in the Git branch.

GitHub Actions remains the clock in the background. The scheduled workflow starts every full hour, but this is not a real-time guarantee. The monitoring job is cancelled automatically after five minutes if it has not finished by then.
Runs of the monitoring workflow share one concurrency group: a new scheduled or manually started run cancels an older one that is still running or waiting instead of queueing behind it. If a run is cancelled during the check, it may be incomplete; the next run continues the check.

## Dashboard in the browser
After every run, the monitoring workflow publishes `dashboard/index.html` and `status.json` together through GitHub Pages. Choose **GitHub Actions** as the source under **Settings > Pages**. The published URL and the last run are then shown in the workflow run. Since Pages status data can be publicly accessible, do not enter private information in `events.json`.

## iPhone
Normal APNs pushes are the next step to be connected. Critical alerts need Apple's special permission.

## Telegram notifications
Telegram is the free primary alert channel.

1. Create a bot in Telegram with `@BotFather` and copy the bot token.
2. Start the bot in Telegram or add it to a group.
3. Find out the chat ID of the target chat.
4. Store these repository secrets in GitHub Actions:

```text
TELEGRAM_BOT_TOKEN
TELEGRAM_CHAT_ID
```

The worker checks the answer of the Telegram Bot API. Telegram values that are not configured are treated as an optional, unconfigured channel and do not stop the monitoring run.

After every worker run, Telegram also sends a summary with the number of checked events, successes, errors and the current distribution of statuses. This run summary is independent of individual status alerts.
