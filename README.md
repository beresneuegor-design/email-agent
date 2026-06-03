# Email Agent

AI-powered email automation agent — reads, triages, and responds to emails using LLMs, with Google Gmail API integration.

```
┌─────────────────────────────────────────────────────────────┐
│                    Gmail Inbox                              │
│  (unread emails, threads, labels)                           │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    email-agent                               │
│                                                             │
│   ┌──────────────────┐   ┌───────────────────────────┐     │
│   │ Gmail Reader     │   │ LLM Processor             │     │
│   │ (fetch unread /  │──►│ (summarize, classify,     │     │
│   │  threads by label)│   │  draft reply)            │     │
│   └──────────────────┘   └────────────┬──────────────┘     │
│                                        │                    │
│   ┌──────────────────┐   ┌────────────▼──────────────┐     │
│   │ Action Router    │   │ Gmail Sender              │     │
│   │ (reply / archive │◄──│ (send drafts, mark read)  │     │
│   │  / flag / snooze)│   └───────────────────────────┘     │
│   └──────────────────┘                                       │
│                                                             │
│   ┌──────────────────────────────────────────────────┐     │
│   │  Telegram / Slack Notification (optional)        │     │
│   └──────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

## Features

- **Gmail API integration** — read, send, and manage emails via OAuth 2.0
- **LLM-powered triage** — classify incoming emails by priority, category, and required action
- **Auto-draft replies** — generate contextual draft responses using Claude or Groq
- **Batched processing** — handles multiple unread emails in a single run
- **Configurable rules** — define custom filters, labels, and response templates
- **Dry-run mode** — preview actions before sending anything

## Quick Start

### 1. Clone and install

```bash
git clone https://github.com/beresneuegor-design/email-agent.git
cd email-agent

python -m venv .venv
source .venv/bin/activate   # or .venv\Scripts\activate on Windows
pip install -r requirements.txt
```

### 2. Set environment variables

```bash
cp .env.example .env
# Edit .env with your keys
```

### 3. Authenticate Google

Place your `credentials.json` from Google Cloud Console in the project root.

### 4. Run

```bash
python main.py
```

## Tech Stack

| Component            | Technology                        |
|----------------------|-----------------------------------|
| Email API            | Google Gmail API (OAuth 2.0)     |
| AI / LLM             | Groq / Claude / Gemini            |
| HTTP client          | httpx                             |
| Language             | Python 3.10+                      |

## Environment Variables

| Variable             | Description                        |
|----------------------|------------------------------------|
| `GROQ_API_KEY`       | Groq API key (for LLM processing)  |
| `ANTHROPIC_API_KEY`  | Claude API key (alternative LLM)   |
| `GEMINI_API_KEY`     | Google Gemini API key              |
| `TG_BOT_TOKEN`       | Telegram bot token (notifications) |
| `TG_CHAT_ID`         | Telegram chat ID (notifications)   |

## License

MIT
