# Credentials Setup

Credentials are **never stored in this repo**. You add them directly inside n8n.

## Telegram API

1. Talk to [@BotFather](https://t.me/BotFather) on Telegram
2. Send `/newbot` and follow the prompts
3. Copy the bot token you receive
4. In n8n: **Settings → Credentials → New → Telegram API**
5. Paste your token and save
6. Assign this credential to every Telegram node in both workflows

## Webhook URL (for Telegram to reach n8n)

Telegram requires a publicly accessible HTTPS URL to send webhook events. For local development, use [ngrok](https://ngrok.com/):

```bash
ngrok http 5678
```

Copy the `https://...ngrok-free.app` URL and set it in `docker/docker-compose.yml`:

```yaml
- WEBHOOK_URL=https://your-url.ngrok-free.app
```

Then restart the container:

```bash
cd docker
docker compose restart
```