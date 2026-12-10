# Chatbot & Conversational AI Development Bootcamp

My work from the **Chatbot & Conversational AI Development Bootcamp** (Tech Istanbul, Oct–Nov 2026): lecture notes and the n8n automations and AI chatbots I built, from a first self-hosted workflow to a two-bot company assistant with RAG.

**Stack:** n8n (self-hosted in Docker) · Google Gemini · PostgreSQL + pgvector · Telegram · Gmail · Google Sheets · Apify · Tavily · Cloudflare Tunnel

## Projects

| # | Project | What it shows |
|---|---------|---------------|
| 00 | [Hello n8n](projects/00-hello-n8n) | Self-hosting n8n with Docker (HW1) |
| 01 | [Form → Sheets → routed emails](projects/01-sheets-form-email) | Forms, Google Sheets, Gmail, routing logic |
| 02 | [Pet shop lead finder](projects/02-petshop-lead-finder) | Apify scraping + AI agent that finds verified contact emails |
| 03 | [AI email assistant](projects/03-email-assistant) | Gmail triage + drafted replies, approved on Telegram (human-in-the-loop) |
| 04 | [Mini ERP stock bot](projects/04-mini-erp-telegram-bot) | Natural-language stock updates on Telegram → Google Sheets (HW2) |
| 05 | [Spotify Knowledge Assistant](projects/05-spotify-rag-assistant) | RAG chatbot with pgvector that refuses to hallucinate (HW3) |
| 06 | [Customer discovery](projects/06-customer-discovery) | Find + web-verify independent local businesses (HW4) |
| 07 | [Haze Brew Co. two-bot assistant](projects/07-haze-brew-co-two-bots) | Final project: staff & customer bots, tools, RAG, role-based access |

## Lecture notes
See [notes/](notes) for my notes on AI basics, prompt engineering, conversation design and RAG. Weeks 4–6 are coming soon.

## Skills practised
- Designing chatbot conversations: intents, entities, fallbacks
- Prompt engineering and structured output
- AI agents with tool calling, memory and fallback models
- Retrieval-augmented generation: chunking, embeddings, vector search, grounding
- Human-in-the-loop approvals for risky actions
- Self-hosting with Docker, webhooks over HTTPS tunnels, OAuth setup

## How to use the workflows
1. Run n8n locally ([setup/](setup)).
2. In n8n: **Workflows → Import from file** → pick a `.json`.
3. Re-create the credentials (Gemini, Google, Telegram, …) and replace placeholders such as `YOUR_GOOGLE_SHEET_ID`, `YOUR_TELEGRAM_CHAT_ID`, `you@example.com`.

> No API keys or personal IDs are included in this repo.
