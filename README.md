# JARVIS Mark 3

A personal AI assistant for Windows, with a separate web app for account-based chat.

**[Try JARVIS live](https://jarvis-beta-woad.vercel.app/)** · [Run the web app locally](#run-the-web-app-locally) · [Set up the Windows assistant](#set-up-the-windows-assistant)

![JARVIS web demo showing a Java study prompt, a follow-up, and the saved conversation](docs/assets/jarvis-web-demo.gif)

*Recorded in the JARVIS web interface with a temporary local account and sample replies.*

## Try the web demo

1. Open the live site and sign in or create an account.
2. Start a conversation with **“Help me plan a 25-minute Java practice session for binary search.”**
3. Follow up with **“Make the last step a quick self-check.”** Reopen the conversation from the sidebar to see both turns.

The hosted web app supports private conversation history, conversation deletion, and daily message limits. The configured AI provider processes chat messages to generate replies.

## Web app and Windows assistant

| | What you can do | Implementation |
| --- | --- | --- |
| **Web app** | Sign in, chat, and revisit or delete conversations. | FastAPI, vanilla JavaScript, and PostgreSQL on Vercel. Local development uses SQLite by default. |
| **Windows assistant** | Chat from a terminal or local dashboard, use voice, set reminders, and work with local tools. | Python CLI, local FastAPI dashboard, provider failover, scheduler, and session memory. Optional integrations include Telegram and Kokoro text-to-speech. |

The web app runs through its own FastAPI entry point and data store. The Windows assistant runs on your machine with its own configuration and tools.

## Run the web app locally

From a fresh checkout, use Python 3.10 or newer.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.web.txt
$env:JARVIS_WEB_ORIGIN = 'http://localhost:8090'
$env:JARVIS_WEB_SECURE_COOKIES = '0'
.\.venv\Scripts\python.exe -m uvicorn api.public:app --host 127.0.0.1 --port 8090
```

Open [localhost:8090](http://localhost:8090). You can create a local account and browse the interface immediately. To enable chat, set the dedicated `JARVIS_WEB_PROVIDER_URL`, `JARVIS_WEB_PROVIDER_KEY`, and `JARVIS_WEB_MODEL` on the server. The [public web guide](docs/PUBLIC_WEB.md) covers provider configuration, storage, and deployment.

## Set up the Windows assistant

Use a separate checkout or environment for the desktop dependencies.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.core.txt
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Configure your model provider in the local `.env`, then start JARVIS.

```powershell
.\.venv\Scripts\python.exe jarvis.py
```

Try `/help` to see commands, `/chain` to inspect providers, or `/tasks` to view scheduled tasks. The [desktop guide](docs/DESKTOP.md) covers voice, integrations, local ports, and troubleshooting.

## Repository guide

| Path | What lives there |
| --- | --- |
| [`api/public.py`](api/public.py), [`web/public/`](web/public/) | Hosted chat app and browser UI |
| [`jarvis.py`](jarvis.py), [`core/`](core/) | Windows CLI, orchestration, provider routing, and scheduling |
| [`api/main.py`](api/main.py), [`skills/`](skills/), [`voice/`](voice/) | Local dashboard API, desktop tools, and speech |
| [`tests/test_public_web.py`](tests/test_public_web.py) | Web authentication, account isolation, conversations, and quotas |

## Verify the web app

The public-web tests use an isolated database and a test responder.

```powershell
.\.venv\Scripts\python.exe -m unittest tests.test_public_web -v
node --check web/public/app.js
```

See [architecture](ARCHITECTURE.md) for system design and [the public web guide](docs/PUBLIC_WEB.md) for the deployment model and current limitations.
