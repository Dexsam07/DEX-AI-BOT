<div align="center">

# 🤖 DEX-AI-BOT

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=3000&pause=1000&color=00C853&center=true&vCenter=true&width=600&lines=DEX-AI-BOT+Telegram+AI+Assistant;Chat+%7C+AI+Replies+%7C+GIFs;Powered+by+DEX+SHYAM+TECH" alt="DEX-AI-BOT" />

<br/>

![Platform](https://img.shields.io/badge/Platform-Telegram-0088cc?style=for-the-badge&logo=telegram&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![AI](https://img.shields.io/badge/AI-Gemini-8E75B2?style=for-the-badge)

**A Telegram AI assistant bot by DEX SHYAM TECH — chat with AI, get smart replies and fun GIFs, right inside Telegram.**

</div>

---

## ✨ Features

- **AI chat replies** powered by Google Gemini (with a custom API fallback)
- **Telegram native** — built on `python-telegram-bot` with webhook support for cloud hosting
- **GIF responses** via the Giphy API
- **Lightweight** — single-file bot (`Dex_ai.py`), easy to deploy on Render or any Python host

## 🚀 Quick Start

### 1. Create your Telegram bot

Talk to [@BotFather](https://t.me/BotFather) on Telegram, create a bot and copy the **bot token**.

### 2. Clone and install

```bash
git clone https://github.com/Dexsam07/DEX-AI-BOT.git
cd DEX-AI-BOT
pip install -r requirements.txt
```

### 3. Set environment variables and run

```bash
export BOT_TOKEN="your_telegram_bot_token"
export GEMINI_API_KEY="your_gemini_api_key"
python Dex_ai.py
```

> **Deploying on Render?** Use build command `pip install -r requirements.txt` and start command `python Dex_ai.py`, and add the environment variables below in the Render dashboard.

## ⚙️ Environment Variables

| Variable | Required | Description |
|---|---|---|
| `BOT_TOKEN` | ✅ Yes | Telegram bot token from BotFather. |
| `GEMINI_API_KEY` | Recommended | Google Gemini API key for AI replies. |
| `HF_TOKEN` | Optional | Hugging Face token (AI fallback). |
| `GIPHY_API_KEY` | Optional | Giphy API key for GIF responses. |
| `CUSTOM_API_URL` | Optional | Custom AI API endpoint. |
| `PORT` | Optional | Web server port (default `8000`; set automatically on Render). |
| `RENDER_EXTERNAL_URL` | Optional | Public URL for the webhook (set automatically on Render). |

## 📱 Community & Contact

<div align="center">

<a href="https://whatsapp.com/channel/0029VbBgXTsKwqSKZKy38w2o"><img src="https://img.shields.io/badge/Join-WhatsApp%20Channel-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp Channel" /></a>
<a href="https://t.me/Dexsam007"><img src="https://img.shields.io/badge/Join-Telegram-0088cc?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a>
<a href="https://wa.me/639542842622"><img src="https://img.shields.io/badge/Contact-%2B63%20954%20284%202622-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="Contact" /></a>

</div>

## ⚠️ Disclaimer

This project is for educational purposes. Keep your bot token and API keys private — never commit them to a public repository.

---

<div align="center">

**© 2026 DEX SHYAM TECH** · Developed by **Dex Shyam Chaudhari**

</div>
