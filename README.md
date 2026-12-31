# SportEvent Registration Monitor

Überwacht die Anmeldeseiten von Sportveranstaltungen und meldet sich per Telegram, sobald eine Anmeldung öffnet oder sich der Status ändert. GitHub Actions prüft die Events stündlich, ein Dashboard zeigt den letzten Stand.

![Dashboard mit Status, Terminen und nächster Prüfung je Event](docs/images/dashboard.png)

*Bild mit erfundenen Events.*

## Kurz gesagt

- Erkennt offen, wenige Plätze, Warteliste, ausverkauft und bekannte Termine
- Prüft nur Events, die gerade fällig sind
- Dashboard über GitHub Pages, mit Suche und Filter
- Zusammenfassung per Telegram nach jedem Lauf

## Starten

Events in `events.json` eintragen, unter **Settings > Pages** als Quelle **GitHub Actions** wählen und für Telegram die Secrets `TELEGRAM_BOT_TOKEN` und `TELEGRAM_CHAT_ID` anlegen.

Lokal: `docker compose up --build`, danach `http://localhost:8000/`.

Format der Events, Ablauf und Telegram: [Handbuch](docs/handbuch.md).
