<div align="center">

# CampusAI-Hub — Multilingual Campus Assistant

**Dockerized multi-service campus AI platform delivering real-time academic, fee, library, scholarship, and admission support across Web Chat and Telegram.**

<p>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11" /></a>
  <a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-NLP%20%26%20NLLB-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" /></a>
  <a href="https://nodejs.org/"><img src="https://img.shields.io/badge/Node.js%2018-Express%20API-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js 18" /></a>
  <a href="https://www.postgresql.org/"><img src="https://img.shields.io/badge/PostgreSQL-15-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL 15" /></a>
  <a href="https://redis.io/"><img src="https://img.shields.io/badge/Redis-7-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis 7" /></a>
  <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose" /></a>
  <a href="https://huggingface.co/facebook/nllb-200-distilled-600M"><img src="https://img.shields.io/badge/NLLB--200-600M%20Translation-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="NLLB-200" /></a>
</p>

<p>
  <a href="#highlights">Highlights</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#multilingual-coverage">Languages</a> •
  <a href="#usage-and-channels">Usage &amp; Channels</a> •
  <a href="#deep-dive">Deep Dive</a>
</p>

</div>

> [!IMPORTANT]
> **Live ERP &amp; LLM Keys:** By default, the university integration layer (`USE_MOCK_DATA=true`) serves built-in demo records for fees, schedules, library hours, admissions, and student grades until `UNIVERSITY_API_BASE` and `UNIVERSITY_API_KEY` are configured (see [UNIVERSITY-API-INTEGRATION.md](UNIVERSITY-API-INTEGRATION.md)). Before running in production or shared environments, replace the sample credentials in `⚙️ Configuration Files/docker-compose.yml` and your root `.env` file with your own NVIDIA OpenAI-compatible key, Google Gemini key, and Telegram bot token.

<a id="highlights"></a>
## Highlights

<table>
  <tr>
    <td width="25%" valign="top">
      <b>Multilingual NLP &amp; NLLB</b><br /><br />
      Decouples lightweight request routing in the FastAPI NLP Engine (<code>:8001</code>) from a dedicated <code>facebook/nllb-200-distilled-600M</code> translation microservice (<code>:8002</code>) covering 12 regional language codes.
    </td>
    <td width="25%" valign="top">
      <b>Multi-Provider AI Routing</b><br /><br />
      Supports NVIDIA OpenAI-compatible endpoints (<code>openai/gpt-oss-120b</code>), Google Gemini (<code>gemini-1.5-flash</code>), pattern-based intent detection, and deterministic multilingual fallback templates.
    </td>
    <td width="25%" valign="top">
      <b>Dual Student Channels</b><br /><br />
      Serves students through an Nginx-proxied web chat portal (<code>:3008</code>, plus React/MUI source components) and an interactive Telegram bot with <code>/start</code>, <code>/help</code>, <code>/status</code>, and inline callbacks.
    </td>
    <td width="25%" valign="top">
      <b>Stateful Persistence &amp; Metrics</b><br /><br />
      Tracks 30-minute multi-turn context in Redis (<code>:6380</code>) with automatic 10-turn summarization, logs conversations and multilingual FAQs in PostgreSQL 15 (<code>:5433</code>), and aggregates daily analytics.
    </td>
  </tr>
</table>

<a id="architecture"></a>
## System Architecture

```mermaid
flowchart LR
    WebUI["Web Chat UI - Nginx :3008"] -->|"POST /chat and /api/"| Backend["Express Backend API :3007"]
    TgUser["Telegram Client"] -->|"Bot Polling"| TgBot["Telegram Bot - python-telegram-bot"]
    Backend -->|"POST /chat"| NLP["FastAPI NLP Engine :8001"]
    TgBot -->|"POST /chat"| NLP
    NLP -->|"POST /translate"| NLLB["NLLB-200 Service :8002"]
    NLP -->|"Session Context"| Redis[("Redis Cache :6380")]
    NLP -->|"Chat Completions"| LLM["NVIDIA API or Gemini or Fallback"]
    NLP -->|"Campus Data"| ERP["University ERP API or Mock Data"]
    Backend -->|"Auth, FAQs and Logs"| PG[("PostgreSQL 15 :5433")]
    Backend -->|"Best-effort Cache"| Redis
```

<a id="quick-start"></a>
## Quick Start

### 1. Clone &amp; Configure Environment

```bash
git clone https://github.com/Nirajd071/CampusAI-Hub.git
cd CampusAI-Hub
cp "⚙️ Configuration Files/.env.example" .env
```

Set your tokens in `.env` (`OPENAI_API_KEY`, `GEMINI_API_KEY`, `TELEGRAM_BOT_TOKEN`, and optional `UNIVERSITY_API_BASE` / `UNIVERSITY_API_KEY`).

> [!NOTE]
> `⚙️ Configuration Files/docker-compose.yml` mounts `./database/schema.sql` and `./database/sample_data.sql` relative to the Compose file directory, while the SQL files currently reside at `🗄️ database/` in the repository root. Ensure Docker can resolve those init scripts (or seed `appdb` from `🗄️ database/schema.sql` and `🗄️ database/sample_data.sql`) when initializing a fresh PostgreSQL volume.

### 2. Launch All Services

```bash
# Start all containers (Postgres, Redis, NLLB Translator, NLP Engine, Backend API, Frontend, Telegram Bot)
./run-campus-ai.sh start

# Or use the demo startup script
./START-DEMO.sh
```

**Service Management Commands:**

```bash
./run-campus-ai.sh status     # Inspect container status and HTTP health checks
./run-campus-ai.sh test       # Send a sample Hindi fee query to http://localhost:8001/chat
./run-campus-ai.sh logs       # Tail recent logs from all Docker Compose services
./run-campus-ai.sh restart    # Restart the full stack
./run-campus-ai.sh stop       # Stop and remove Compose containers
./run-campus-ai.sh telegram   # Interactive @BotFather token setup for Telegram
```

### 3. Verify Health &amp; Multilingual Chat

```bash
# Run the automated service health and EN/HI/BN/TA chat verification suite
./QUICK-DEMO-TEST.sh
```

| Service | Host Port | Primary Access / Verification URL |
|---|---|---|
| **Web Chat UI (`campus_frontend`)** | `3008` | `http://localhost:3008` |
| **Backend API (`campus_backend`)** | `3007` | `http://localhost:3007/health` |
| **NLP Engine (`campus_nlp`)** | `8001` | `http://localhost:8001/docs` (Swagger UI) &amp; `/health` |
| **NLLB Translator (`campus_nllb_translator`)** | `8002` | `http://localhost:8002/health` &amp; `/languages` |
| **PostgreSQL (`campus_postgres`)** | `5433` | `localhost:5433` (container `5432`, DB `appdb`) |
| **Redis (`campus_redis`)** | `6380` | `localhost:6380` (container `6379`) |

<a id="multilingual-coverage"></a>
## Language Coverage by Layer

Different layers of the codebase implement distinct language sets; the table below reflects exact code support across each component:

| Language | Code | NLLB-200 Token (`:8002`) | Web UI Dropdown (`index.html`) | `LanguageDetector` &amp; SQL FAQs | `RealTimeAIService` Fallbacks |
|---|---|---|---|---|---|
| **English** | `en` | `eng_Latn` | Yes | Yes | Direct / Template |
| **Hindi** | `hi` | `hin_Deva` | Yes | Yes | Direct / Template |
| **Bengali** | `bn` | `ben_Beng` | Yes | Yes | Direct / Template |
| **Tamil** | `ta` | `tam_Taml` | Yes | Yes | Direct / Template |
| **Marathi** | `mr` | `mar_Deva` | Yes | Yes | English / Template |
| **Telugu** | `te` | `tel_Telu` | Yes | — | Template |
| **Kannada** | `kn` | `kan_Knda` | Yes | — | Template |
| **Malayalam** | `ml` | `mal_Mlym` | Yes | — | Template |
| **Gujarati** | `gu` | `guj_Gujr` | Yes | — | English / Template |
| **Punjabi** | `pa` | `pan_Guru` | Yes | — | English / Template |
| **Nepali** | `ne` | `npi_Deva` | — | — | Direct Prompt |
| **Urdu** | `ur` | `urd_Arab` | — | — | English / Template |

<a id="usage-and-channels"></a>
## Usage &amp; Channels

### REST Chat Examples

Send queries directly to the Backend API proxy (`POST http://localhost:3007/chat`, which logs turns into PostgreSQL) or directly to the NLP Engine (`POST http://localhost:8001/chat`):

```bash
# English fee query via Express Backend proxy
curl -X POST http://localhost:3007/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "What are the semester fee deadlines?", "language": "en", "session_id": "demo-en"}'

# Hindi query with automatic script detection via NLP Engine
curl -X POST http://localhost:8001/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "मेरी फीस की जानकारी दें", "session_id": "demo-hi"}'

# Standalone NLLB-200 translation check
curl -X POST http://localhost:8002/translate \
  -H "Content-Type: application/json" \
  -d '{"text": "The central library is open until 10 PM.", "source_language": "en", "target_language": "ta"}'
```

### Telegram Bot Channel

Configure `TELEGRAM_BOT_TOKEN` via `./setup-telegram.sh` (or in `.env`). When configured, `🤖 telegram-bot/bot.py` starts polling and supports:

- **`/start`** — Welcome overview plus inline buttons (`Check Fees`, `My Schedule`, `Library Info`, `Admissions`).
- **`/help`** — Supported commands and example English/Hindi queries.
- **`/status`** — Queries `GET ${NLP_API_URL}/health` and reports engine readiness.
- **Natural-language messages** — Sends `"platform": "telegram"` to `POST /chat` and attaches intent-specific follow-up inline keyboards (`fees`, `schedule`, `library`). If `TELEGRAM_BOT_TOKEN` is missing, the container stays idle instead of crash-looping.

### Related Setup Guides

- [GEMINI-SETUP.md](GEMINI-SETUP.md) — Configuring Google Gemini (`AIzaSy...`) for contextual multi-topic responses.
- [UNIVERSITY-API-INTEGRATION.md](UNIVERSITY-API-INTEGRATION.md) — Replacing mock campus responses with live university SIS/ERP REST endpoints.
- [REAL-TIME-SETUP.md](REAL-TIME-SETUP.md) — Optional WebSocket (`:3009`), SSO, push notification, and Nginx SSL deployment blueprint (interactive helper: [setup-realtime.sh](setup-realtime.sh)).

<a id="deep-dive"></a>
## Architecture &amp; Reference Deep Dive

<details>
<summary><b>1. NLP Engine Pipeline, Intent Classifier &amp; Context Manager</b></summary>

- **Language Detection (`🧠 nlp-engine/services/language_detector.py`):** Evaluates incoming text through a 4-stage cascade: (1) Unicode script ranges for Devanagari (`hi`/`mr` disambiguated by common words), Bengali (`bn`), and Tamil (`ta`); (2) common-word pattern matching; (3) `langdetect` probabilities; and (4) optional FastText `lid.176.bin` if present locally.
- **Intent Classification (`🧠 nlp-engine/services/intent_classifier.py`):** Recognizes 10 intents (`fee_inquiry`, `scholarship_info`, `timetable_query`, `academic_policy`, `facility_info`, `admission_help`, `general_info`, `greeting`, `complaint`, `unknown`) via multilingual regex patterns, keyword scoring, and question-word fallback, extracting entities such as currency amounts, semester numbers, dates, course codes (`CS101`), and scholarship categories.
- **Real-Time AI Routing (`🧠 nlp-engine/services/ai_service.py`):** `RealTimeAIService` analyzes intent (OpenAI-compatible LLM JSON extraction with pattern fallback), fetches live or mock campus records (`fees`, `schedule`, `admission`, `grades`, `library`), and generates responses via NVIDIA-hosted `openai/gpt-oss-120b` (10s timeout) or Gemini `gemini-1.5-flash`, falling back to language-specific templates if external APIs are unavailable.
- **Session Context (`🧠 nlp-engine/services/context_manager.py`):** Stores per-session history in Redis (`context:<session_id>`) with a 30-minute expiration and automatic fallback to an in-memory dictionary. When history exceeds `10` turns, older turns are summarized into `topics_discussed` and `intents_used`.

</details>

<details>
<summary><b>2. HTTP Endpoints &amp; PostgreSQL Schema Reference</b></summary>

**Express Backend API (`🔧 backend-api/server.js`, port `3007`):**

| Method &amp; Path | Auth | Behavior |
|---|---|---|
| `GET /health` | Public | Returns service status plus PostgreSQL and Redis connection states |
| `POST /chat` | Public | Forwards `{message, session_id, language}` to NLP Engine and logs to `conversations` |
| `POST /api/auth/register` | Public | Registers user in `users` (`bcryptjs` hash) and issues 24h JWT |
| `POST /api/auth/login` | Public | Authenticates by `username` or `email` and returns 24h JWT |
| `GET /api/faqs` | Public | Lists active FAQs localized by `?language=`, filtered by `category` or `intent` |
| `POST /api/faqs` | JWT | Inserts multilingual FAQ entries (`_en`, `_hi`, `_bn`, `_ta`, `_mr`) |
| `POST /api/conversations` | Public | Upserts `conversation_sessions` and logs turns in `conversation_messages` |
| `GET /api/analytics/daily-metrics` | JWT | Reads or computes `daily_metrics` for `?date=YYYY-MM-DD` |

**FastAPI NLP Engine (`🧠 nlp-engine/main.py`, port `8001`):**

| Method &amp; Path | Behavior |
|---|---|
| `GET /health` | Component readiness and uptime across detector, classifier, context, and generator |
| `POST /chat` | Full pipeline: language detection, context lookup, AI response, background log, context update |
| `POST /detect-language` | Runs `LanguageDetector` and returns code, confidence, and supported codes |
| `POST /classify-intent` | Runs `IntentClassifier` and returns intent, confidence, and extracted entities |
| `GET /context/{session_id}` | Retrieves stored session context and turn history |
| `DELETE /context/{session_id}` | Clears session context from Redis or in-memory store |
| `GET /metrics` | Request counts, rolling average latency (ms), supported languages, and intents |

**NLLB Translation Service (`🌐 nllb-translator/main.py`, port `8002`):**

| Method &amp; Path | Behavior |
|---|---|
| `GET /health` | Reports model load state (`loading` or `healthy`), device (`cpu`/`cuda`), and 12 codes |
| `POST /translate` | Translates `{text, source_language, target_language}` via `facebook/nllb-200-distilled-600M` (beam=5) |
| `GET /languages` | Returns ISO-to-FLORES-200 mapping dictionary |

**PostgreSQL Schema (`🗄️ database/schema.sql`):** `users`, `faq_categories`, `faqs`, `conversations`, `conversation_sessions`, `conversation_messages`, and `daily_metrics`.

</details>

<details>
<summary><b>3. Repository Structure</b></summary>

```text
CampusAI-Hub/
├── ⚙️ Configuration Files/
│   ├── .env.example                 # Template environment variables (DB, Redis, LLM, ERP, Telegram)
│   ├── .gitignore
│   └── docker-compose.yml           # 7-service orchestration (Postgres, Redis, NLP, NLLB, Backend, Frontend, Bot)
├── 🌐 frontend/
│   ├── Dockerfile                   # Multi-stage Node 18 React build -> Nginx 3008
│   ├── index.html                   # Active KPRIET Campus Assistant web UI (10-language selector)
│   ├── debug.html                   # Frontend diagnostics page
│   ├── nginx.conf                   # Reverse proxy (/api/, /chat, /health -> backend-api:3007)
│   ├── package.json                 # React 18, TypeScript, Material UI v5, i18next, socket.io-client
│   ├── public/kpriet-logo.png
│   └── src/                         # React/TS components (App.tsx, ChatWidget.tsx, ChatContext.tsx, MessageBubble.tsx)
├── 🌐 nllb-translator/
│   ├── Dockerfile                   # Python 3.11 FastAPI container (:8002)
│   ├── main.py                      # Async NLLB-200-distilled-600M translation microservice
│   └── requirements.txt             # FastAPI, PyTorch 2.1.0, Transformers 4.35.0, SentencePiece
├── 🔧 backend-api/
│   ├── Dockerfile                   # Node 18 Alpine non-root API container (:3007)
│   ├── package.json                 # Express, pg, redis, jsonwebtoken, bcryptjs, winston, helmet
│   └── server.js                    # Auth, FAQ CRUD, /chat proxy, analytics aggregation
├── 🧠 nlp-engine/
│   ├── Dockerfile                   # Lightweight Python 3.11 FastAPI container (:8001, 2 Uvicorn workers)
│   ├── requirements.txt             # FastAPI, langdetect, openai, google-generativeai, redis, httpx
│   ├── main.py                      # NLP FastAPI server, middleware metrics, /chat orchestration
│   ├── config/settings.py           # Pydantic BaseSettings
│   ├── services/
│   │   ├── ai_service.py            # NVIDIA OpenAI, Gemini, NLLB HTTP client & template fallbacks
│   │   ├── context_manager.py       # Redis + in-memory 30-min session store & turn summarizer
│   │   ├── india_nepal_ai.py        # Standalone 12-language NLLB + DialoGPT pipeline module
│   │   ├── intent_classifier.py     # Multilingual regex/keyword intent & entity extractor
│   │   ├── language_detector.py     # Unicode script, pattern, langdetect & FastText detector
│   │   ├── multilingual_ai_service.py
│   │   ├── response_generator.py    # Template response & human-escalation rules
│   │   ├── simple_multilingual.py   # LLM translation fallback helper
│   │   ├── university_api.py        # University ERP REST client + mock campus records
│   │   └── university_api_service.py
│   └── utils/logger.py
├── 🤖 telegram-bot/
│   ├── Dockerfile                   # Python 3.11 polling bot container
│   ├── bot.py                       # /start, /help, /status, text chat & inline button handlers
│   └── requirements.txt             # python-telegram-bot>=20.0, aiohttp, python-dotenv
├── 🗄️ database/
│   ├── schema.sql                   # PostgreSQL schema (6 core tables + UUID extension + GIN/B-tree indexes)
│   └── sample_data.sql              # Seed categories & English/Hindi sample FAQs
├── KPRIET Logo Variations/          # Institution logo PNG assets
├── run-campus-ai.sh                 # One-command stack lifecycle & health CLI
├── START-DEMO.sh                    # Demo startup & service readiness check
├── QUICK-DEMO-TEST.sh               # Curl-based health & EN/HI/BN/TA verification
├── FINAL-DEMO-TEST.py               # Asyncio aiohttp test runner
├── setup-telegram.sh                # Interactive Telegram token configurator
├── setup-realtime.sh                # Interactive ERP, WebSocket (:3009), and Nginx SSL wizard
├── test-connection.html             # Standalone browser connectivity check against :3007
├── GEMINI-SETUP.md                  # Gemini API setup guide
├── REAL-TIME-SETUP.md               # Production ERP, SSO, WebSocket & SSL roadmap
└── UNIVERSITY-API-INTEGRATION.md    # SIS/ERP endpoint contract & integration checklist
```

</details>
