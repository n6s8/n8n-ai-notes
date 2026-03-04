# 🧠 n8n AI Notes

> Open-source n8n workflows for AI-powered academic note-taking via Telegram.

Send a PDF or TXT lecture file to your Telegram bot → get back structured notes with key points, concept definitions, and review questions — automatically.

---

## 📐 Architecture

```
Telegram Bot
    │
    ▼
telegram_ingest_v1        ← receives file, routes by type (PDF / TXT)
    │
    ▼
ai_note_structurer_v1     ← reads file, calls local LLM (Ollama), validates schema
    │
    ▼
Telegram Bot              ← sends back structured notes
```

### Workflows

| Workflow | Description |
|---|---|
| `telegram_ingest_v1` | Telegram trigger → detects PDF or TXT → saves to disk → calls structurer → replies with notes |
| `ai_note_structurer_v1` | Reads file from disk → extracts text → sends to Ollama LLM → parses & validates JSON → returns structured notes |

---

## ⚙️ Local Setup

### Prerequisites

- [Docker](https://www.docker.com/get-started/) + Docker Compose
- [Ollama](https://ollama.com/) running locally (default: `http://host.docker.internal:11434`)
- A Telegram Bot token ([create one via @BotFather](https://t.me/BotFather))

### 1. Clone the repo

```bash
git clone https://github.com/n6s8/n8n-ai-notes.git
cd n8n-ai-notes
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env` and set your ngrok webhook URL:

```env
WEBHOOK_URL=https://your-ngrok-url.ngrok-free.app
```

> **Note:** Telegram Bot Token is NOT set here — you'll add it inside n8n in step 5.

### 3. Start n8n

```bash
cd docker
docker compose up -d
```

n8n will be available at: **http://localhost:5678**

### 4. Import workflows

In the n8n UI:
1. Go to **Workflows → Import from file**
2. Import `workflows/ai_note_structurer_v1.json` first
3. Then import `workflows/telegram_ingest_v1.json`
4. In `telegram_ingest_v1`, update the **"Call ai_note_structurer_v1"** node with the correct workflow ID from step 2

### 5. Add credentials

1. In n8n go to **Settings → Credentials → Add credential**
2. Add a **Telegram API** credential with your bot token
3. Assign it to all Telegram nodes in both workflows

### 6. Activate & test

- Activate both workflows (toggle top-right in each workflow)
- Send a `.pdf` or `.txt` file to your Telegram bot
- You'll receive structured notes back in the chat

---

## 📁 Project Structure

```
n8n-ai-notes/
├── docker/
│   └── docker-compose.yml      # n8n container config
├── workflows/
│   ├── telegram_ingest_v1.json      # Telegram ingest workflow
│   └── ai_note_structurer_v1.json   # AI structuring workflow
├── credentials/
│   └── README.md               # How to set up credentials
├── files/
│   └── ingest/
│       ├── pdf/                # PDF files saved here at runtime
│       └── txt/                # TXT files saved here at runtime
├── .env.example                # Environment variable template
├── .gitignore
└── README.md
```

---

## 📤 Output Format

The bot replies with a formatted message like:

```
🧪 Notes: Lecture Title

✅ Key Points:
• Point one
• Point two

📚 Concepts & Definitions:
1) Concept Name
   Definition: ...
   Examples: example1, example2

📝 Review Questions:
1) Question: ...
   Answer: ...
```

---

## 🤖 LLM Configuration

By default the `ai_note_structurer_v1` workflow posts to:

```
http://host.docker.internal:11434/api/generate
```

This works when Ollama is running on the same machine as Docker. To use a different model or endpoint, edit the **`llm_structuring_engine`** node in the workflow.

Recommended models: `llama3`, `mistral`, `phi3`

---

## 🤝 Contributing

Pull requests are welcome! Please open an issue first to discuss major changes.

---

## 📄 License

MIT