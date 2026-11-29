# BizPadi

A WhatsApp AI companion for Nigerian small businesses. Owners chat with BizPadi in English, Yoruba, Hausa, Pidgin or French. It learns about their business, matches them to grants, loans and funding programmes they actually qualify for, walks them through the documents each application needs, and reminds them before deadlines close.

Nothing to download. If you can send a WhatsApp message or a voice note, you can use it.

## The problem

Nigeria has real funding for small businesses: TEF, Bank of Industry, SMEDAN, LSETF, NIRSAL and more. Most owners never apply, because they do not hear about the right programme in time, cannot tell if they qualify, or get stuck on paperwork like CAC registration and tax IDs. BizPadi puts that knowledge inside the chat app they already use every day.

## What it does

- **Onboarding in your language**: the first message offers a language menu, and every reply after that stays in the chosen language
- **Business profile**: through normal conversation it collects business type, location, stage, monthly revenue, team size, CAC status and the biggest challenge
- **Funding matchmaking**: scores each opportunity against the profile on sector, stage and location, and returns the best fits with amount, deadline and eligibility
- **Document readiness**: walks through each required document one at a time (valid ID, CAC certificate, TIN, bank statement and so on), explains what it looks like and how to get it, and gives a readiness score
- **Voice notes**: transcribes voice messages, so owners who prefer talking to typing are fully supported
- **Deadline alerts and weekly digest**: scheduled reminders before application windows close, plus a weekly summary of new matches
- **Application tracking**: keeps a record of what the user has applied for

## Funding programmes in the seed data

Tony Elumelu Foundation Entrepreneurship Programme, Bank of Industry MSME Loan, SMEDAN Enterprise Development Programme, NIRSAL AGSMEIS Loan, YouWiN Connect, Lagos State Employment Trust Fund (LSETF), VC4A programmes, Cartier Women's Initiative, Fidelity Bank SME Loans and the CBN MSME Development Fund. Each one carries its eligibility rules and a document checklist in `backend/data/opportunities.py`.

## How it works

```
WhatsApp user
   │  message or voice note
   ▼
Twilio WhatsApp ──► POST /webhook/whatsapp (FastAPI)
                        │
                        ├── duplicate message guard
                        ├── voice note → AethexAI transcription (Groq Whisper fallback)
                        ├── conversation state machine (onboarding, profile, matching, documents)
                        ├── Groq LLM with the BizPadi system prompt and funding knowledge
                        ├── matching engine (keyword scoring on sector, stage, location)
                        └── PostgreSQL (Supabase) or in-memory store
                        │
                        ▼
                   TwiML reply, long answers split across messages
```

## Repo layout

```
tonative-sme-bot/
├── backend/
│   ├── main.py                 FastAPI app, startup checks, global error handler
│   ├── app/
│   │   ├── routers/
│   │   │   ├── webhook.py      Twilio WhatsApp webhook
│   │   │   ├── api.py          health, status, profiles, matches, history, reminders
│   │   │   └── test.py         /chat endpoint for testing without WhatsApp
│   │   ├── services/           llm, matching, document_flow, voice, aethex,
│   │   │                       whatsapp, reminders, conversation, database
│   │   ├── core/               config, prompts, knowledge base
│   │   └── models/schemas.py
│   ├── data/
│   │   ├── opportunities.py    curated funding programmes
│   │   └── schema.sql          Supabase tables
│   ├── render.yaml             Render deployment
│   └── .env.example
└── landing/                    React + Vite marketing site
```

## API

| Method | Route | Purpose |
|--------|-------|---------|
| POST | `/webhook/whatsapp` | Incoming WhatsApp messages from Twilio |
| POST | `/chat` | Test the bot over plain HTTP |
| GET | `/health` | Health check |
| GET | `/status` | Live status of the LLM, transcription, database and Twilio |
| GET | `/opportunities` | All funding programmes |
| GET | `/profile/{phone}` | A user's business profile |
| GET | `/profile/{phone}/matches` | Matched opportunities for that user |
| GET | `/history/{phone}` | Conversation history |
| GET | `/applications/{phone}` | Applications the user is tracking |
| POST | `/reminders/send-deadline-alerts` | Trigger deadline reminders (call from a cron job) |
| POST | `/reminders/send-weekly-digest` | Trigger the weekly digest |

## Run the backend

```bash
cd backend
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env              # then fill in your keys
uvicorn main:app --reload --port 8000
```

Open http://localhost:8000/docs for the interactive API.

To connect WhatsApp, point your Twilio sandbox webhook at `https://<your-host>/webhook/whatsapp`.

### Environment variables

| Key | Purpose |
|-----|---------|
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_WHATSAPP_NUMBER` | WhatsApp gateway |
| `GROQ_API_KEY` | LLM replies, language detection and fallback transcription |
| `AETHEX_API_KEY` | Primary voice note transcription |
| `DATABASE_URL` | PostgreSQL connection string (Supabase). Leave empty to use in-memory storage |
| `PUBLIC_URL` | Public base URL of the deployed backend |
| `DEBUG` | Verbose logging when `true` |

Run `backend/data/schema.sql` in the Supabase SQL editor to create the tables.

## Run the landing page

```bash
cd landing
pnpm install
pnpm dev
```

## Deploy

- **Backend**: Render, with the root directory set to `backend` (config in `render.yaml`)
- **Landing page**: Vercel or Netlify

## Stack

Python, FastAPI, httpx, asyncpg, PostgreSQL (Supabase), Twilio WhatsApp API, Groq, AethexAI, React and Vite.

Built by [Abdullahi Oriola](https://github.com/Astronomox).
