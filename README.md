# FindCarBot

A Russian-language Telegram bot for searching mobile.de listings by maximum price and mileage. The search URL also fixes the model filters and automatic transmission, so results cover only a subset of the marketplace.

## Start a search

1. Install Node.js and npm with support for Puppeteer's Chromium browser. Run `npm ci` in the repository root.
2. Set `BOT_TOKEN` in a local `.env` file. Review the username list in the `/start` handler in [index.js](index.js) and configure your own Telegram username for testing.
3. Run `npm start` and send `/start` to the bot.
4. Use the price and mileage buttons. Enter digits only, for example `15000` euros and `80000` kilometres. Once both values are set, start the search.

The bot posts the search URL and reads listing details from the results pages. Compare the URL with the returned listings if results look incomplete.

## Maintenance

[config.js](config.js) holds browser settings and [variables.js](variables.js) contains chat text and controls. The search parameters and progress flags are shared within the process. Use one chat at a time and only access listings where automated retrieval is permitted.
