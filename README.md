# DEX-AI-BOT

<div align="center">

![Platform](https://img.shields.io/badge/Platform-Telegram-0088cc?style=for-the-badge&logo=telegram&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![DEX SHYAM TECH](https://img.shields.io/badge/DEX%20SHYAM%20TECH-Official-FFD700?style=for-the-badge)

**A Telegram AI assistant bot by DEX SHYAM TECH — AI chat replies and GIFs inside Telegram.**

</div>

## ✨ Features

- AI chat replies powered by Google Gemini (with a custom API fallback)
- Built on `python-telegram-bot` with webhook support for cloud hosting
- GIF responses via the Giphy API
- Single-file bot (`Dex_ai.py`), easy to deploy

## 🚀 Quick Start

1. Create a bot with [@BotFather](https://t.me/BotFather) and copy the bot token.
2. Clone and install:

```bash
git clone https://github.com/Dexsam07/DEX-AI-BOT.git
cd DEX-AI-BOT
pip install -r requirements.txt
```

3. Set environment variables and run:

```bash
export BOT_TOKEN="your_telegram_bot_token"
export GEMINI_API_KEY="your_gemini_api_key"
python Dex_ai.py
```

> Deploying on Render? Build command `pip install -r requirements.txt`, start command `python Dex_ai.py`, and add the variables below in the dashboard.

## ⚙️ Environment Variables

| Variable | Required | Description |
|---|---|---|
| `BOT_TOKEN` | ✅ Yes | Telegram bot token from BotFather. |
| `GEMINI_API_KEY` | Recommended | Google Gemini API key for AI replies. |
| `HF_TOKEN` | Optional | Hugging Face token (AI fallback). |
| `GIPHY_API_KEY` | Optional | Giphy API key for GIF responses. |
| `CUSTOM_API_URL` | Optional | Custom AI API endpoint. |
| `WEBHOOK_SECRET` | Recommended | If set, Telegram webhook requests are verified against this secret. |
| `PORT` / `RENDER_EXTERNAL_URL` | Optional | Set automatically on Render. |

## ⚠️ Disclaimer

Educational purposes only. Keep your bot token and API keys private — never commit them to a public repository.

---

<p align="center">
  <a href="https://whatsapp.com/channel/0029VbBgXTsKwqSKZKy38w2o"><img src="https://img.shields.io/badge/Join-WhatsApp%20Channel-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp Channel"/></a>
  <a href="https://wa.me/639542842622"><img src="https://img.shields.io/badge/Contact-%2B63%20954%20284%202622-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="Contact"/></a>
</p>

<div align="center"><b>© 2026 DEX SHYAM TECH</b> · Developed by <b>Dex Shyam Chaudhari</b></div>
