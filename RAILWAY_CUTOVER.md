# Railway preparation — Aktiv-Lyca.com

- Canonical production domain: `https://aktiv-lyca.com`
- GitHub repository: `ariandomimate-blip/Aktiv-Lyca`
- Branch: `main`
- Runtime: Node.js 20+, `npm install`, `npm start` (`node server.js`).

## Safe first deployment

Set `PUBLIC_BASE_URL=https://aktiv-lyca.com` and `REDIRECT_TO_CANONICAL=true` when the custom domain is attached.

**Keep the Telegram bot disabled on Railway until an explicit cutover:**
- Set `TELEGRAM_SERVICE_ENABLED=false` before the first Railway start.
- Do not copy `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET`, admin chat IDs, or webhook configuration to Railway yet.
- Keep the existing Render service and bot active. Do not disable Render from this deployment.
- At cutover, first disable the bot/service on Render, verify it is stopped, then configure the Telegram token and webhook on Railway and set `TELEGRAM_SERVICE_ENABLED=true`. Test /health, webhook delivery, order creation and duplicate-update handling before announcing the switch.

Never commit credentials. Transfer secrets only through Railway's encrypted Variables UI/API after the Render side is disabled.
