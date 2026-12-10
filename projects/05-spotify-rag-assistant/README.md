# 05 · Spotify Knowledge Assistant: RAG chatbot (Homework 3)

A chatbot that answers questions about Spotify only from public sources, and says "I don't know" when the answer isn't there, instead of making something up.

## How it works
RAG (Retrieval-Augmented Generation) means: first find the right information, then let the AI answer using only that.

**Workflow 1: Ingest** (`spotify-ingest.json`, run once)
1. **Manual Trigger** starts it.
2. **HTTP Request** downloads two public sources: the Spotify article from Wikipedia (API) and the Spotify Newsroom "Company info" page.
3. **HTML Extract + Edit Fields** clean the text and tag each one with its source.
4. **Text Splitter** cuts the text into chunks of 1000 characters, with 200 characters of overlap so no sentence is lost at the edges.
5. **Gemini Embeddings** turns every chunk into a vector (a list of numbers that captures its meaning).
6. **pgvector** stores all 88 chunks in the table `spotify_docs`.

![Workflow](ingest.png)

**Workflow 2: Chat** (`spotify-chat.json`)
1. **Chat Trigger**: the user asks a question in the n8n chat.
2. **AI Agent (Gemini)** calls the `spotify_knowledge` tool, which searches pgvector for the 4 chunks most similar to the question.
3. The agent answers **only** from those chunks and names the source. If the answer isn't there, it says so.
4. **Memory** keeps the last messages so follow-up questions work.

![Workflow](chat.png)

## RAG settings
| Setting | Value |
|---------|-------|
| Sources | Wikipedia (Spotify article), Spotify Newsroom "Company info" |
| Chunking | Recursive character splitter, size 1000, overlap 200 → 88 chunks |
| Embeddings | `gemini-embedding-001` (3072 dims) |
| Vector DB | PostgreSQL + pgvector (Docker) |
| Top-K | 4 |
| Chat model | Gemini 3.1 Flash Lite |

## Tests
1. *What subscription plans does Spotify offer?* → Free, Individual, Duo, Family, Student (source: Wikipedia) ✅
2. *How many podcasts and audiobooks?* → answered from both sources ✅
3. *What is Spotify's support phone number?* (not in the sources) → "Sorry, I do not have this information in my sources." ✅ no hallucination

PUT YOUR TEST PICTURE LINE HERE

## What I learned
- How a RAG pipeline works: load → chunk → embed → store → retrieve → answer
- Choosing chunk size, overlap and Top-K
- Running PostgreSQL with pgvector in Docker as a vector database
- Writing a grounding prompt that stops the AI from inventing answers
- Testing for hallucinations with a question the sources can't answer

## Tools used
n8n · Google Gemini (chat + embeddings) · PostgreSQL + pgvector · Docker

## Try it
1. Start a pgvector container (see [setup/](../../setup)).
2. Import both JSON files into n8n and connect your own Gemini and Postgres credentials.
3. Run **Ingest** once, then open the **Chat** workflow and ask a question.
