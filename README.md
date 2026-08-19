# Solana Price Alert — n8n

Alerts you on Telegram when an SPL token's price crosses a threshold — price via the public
Jupiter API, no API key required, no external database. Alerts only once on the state change
(not-past → past threshold), doesn't repeat on every run while the price stays past it: no
cooldown to configure.

## Why

You want to know when an SPL token you're following crosses a price (entry, exit, liquidation)
without keeping a chart open all day.

## Setup (5 minutes)

1. Import `solana-price-alert.json` into n8n (Workflows → Import from File).
2. Environment variable `TOKEN_MINT` = the SPL mint address of the token to watch.
3. Environment variable `PRICE_THRESHOLD` = the price in USD that triggers the alert.
4. Environment variable `DIRECTION` = `above` (default) or `below`.
5. Create a Telegram bot (talk to [@BotFather](https://t.me/BotFather), `/newbot`, copy the
   token) and connect the `telegramApi` credential in the **"Alert on Telegram"** node. For
   Discord: replace that node with an HTTP Request POST to a Discord webhook.
6. Put your Telegram `chat_id` in the `TELEGRAM_CHAT_ID` environment variable.
7. Activate the workflow.

State (past threshold or not) lives in the workflow's internal storage
(`$getWorkflowStaticData`), so it survives n8n restarts with no database needed.

## More ready-to-use automations (paid, same principle: import and go)

If this was useful, other tested n8n packages — not demos, packages I actually use and sell as
they are — are here, $14.99 each or $39.99 for a bundle of 5, USDC payment, automatic delivery:

- **Solana Token Price Alert (Pro)** — dual threshold (above AND below together) and
  configurable cooldown instead of a single state change.
- **Solana Wallet Watcher** — alerts when a wallet moves SPL tokens above a threshold.
- **Website Change Watcher** — watches a page and alerts only when it actually changes.
- **Secure Lead Capture** — contact form with no third-party services, with anti-spam checks.
- **RSS Keyword Alert** — alerts you only for articles matching the keywords you choose.

👉 **https://deusacc.github.io/store/?src=github-readme-solana-price-alert**

## License

MIT — use it, modify it, redistribute it however you like.
