# OpenClaw Railway Deploy

One-click deploy OpenClaw to Railway.app for free 24/7 hosting!

## 🚀 Deploy Now

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/new/template?template=https://github.com/CreatorAmit0721/openclaw-railway)

## ⚡ Quick Setup

1. Click **"Deploy on Railway"** button above
2. Create free Railway account (GitHub login)
3. Railway automatically builds and deploys
4. Get your public URL in ~2 minutes

## 🔧 Configuration

After deploy, set these environment variables in Railway Dashboard:

| Variable | Description | Example |
|----------|-------------|---------|
| `OPENCLAW_TELEGRAM_TOKEN` | Your Telegram Bot Token | `123456:ABC-DEF...` |
| `OPENCLAW_MODEL` | AI Model | `ollama/kimi-k2.5:cloud` |
| `OPENCLAW_GATEWAY_PORT` | Port | `18789` |

## 📱 Connect Telegram

Once deployed:

1. Copy your Railway URL (e.g., `https://openclaw.up.railway.app`)
2. Set Telegram webhook:
   ```
   https://api.telegram.org/bot<YOUR_TOKEN>/setWebhook?url=https://YOUR_RAILWAY_URL/webhook/telegram
   ```

## 🛠️ Support

- Railway Docs: https://docs.railway.app
- OpenClaw Docs: https://docs.openclaw.ai
- Issues: https://github.com/CreatorAmit0721/openclaw-railway/issues

---

**Made with ❤️ by CreatorAmit0721**
