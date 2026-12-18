# fx-calendar

A calendar feed of high-impact economic news for **USD, GBP and EUR**, which you can subscribe to in Apple Calendar, Google Calendar or Outlook.

Forex Factory offers a weekly calendar export, but it includes every currency and impact level. This repo filters it down to the releases most likely to move the dollar, pound and euro, such as CPI, interest rate decisions and US retail sales.

## Subscribe

Copy this link:

```
https://raw.githubusercontent.com/yamin-ib/fx-calendar/main/high-impact.ics
```

**iPhone:** Calendar > Calendars > Add Calendar > Add Subscription Calendar, then paste the link.

**Mac:** Calendar > File > New Calendar Subscription, then paste the link. Set Auto-refresh to "Every hour" and untick "Remove Alerts".

**Google Calendar (on a computer):** next to "Other calendars", click + > From URL, then paste the link.

Subscribe to the link rather than importing a downloaded file, because an imported copy won't update.

## What you get

- High-impact USD, GBP and EUR events for the current week
- Forecast and previous figures, where available
- An alert 10 minutes before each event, if your calendar app allows alerts from subscribed calendars
- Times shown in your device's time zone

## How it works

A GitHub Actions workflow, [`calendar.yml`](.github/workflows/calendar.yml), is scheduled to run every 6 hours. It:

1. downloads Forex Factory's weekly export
2. keeps only the chosen currencies and impact levels
3. writes the result to [`high-impact.ics`](high-impact.ics)

If the download fails or comes back empty, the last good calendar stays in place.

## Make your own version

Fork the repo, enable workflows in the **Actions** tab, and edit these lines in `calendar.yml`:

```yaml
CURRENCIES: "USD,GBP,EUR"
IMPACTS: "High"          # e.g. "High,Medium"
ALERT_MINUTES: "10"
```

Then subscribe using your own username in the link.

## Limitations

- Only the current week is covered. The next week appears once Forex Factory updates its export, and quiet weeks may have few or no events.
- Actual results are not included.
- Calendar apps refresh on their own schedule, so late changes to a release time may not show up straight away.

## Disclaimer

This is an unofficial personal project, not affiliated with or endorsed by Forex Factory. The event data comes from [Forex Factory](https://www.forexfactory.com/calendar) and belongs to its respective owners. It may be wrong, late or incomplete, so check the original source before making trading decisions. Nothing here is financial advice.
