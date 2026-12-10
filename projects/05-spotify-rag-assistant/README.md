# 05 · Spotify Knowledge Assistant: RAG chatbot (Homework 3)

A chatbot that answers questions about Spotify **only from public sources**, and says "I don't know" when the answer isn't there.

## Workflows
| File | What it does |
|------|--------------|
| `spotify-ingest.json` | Manual Trigger → Wikipedia API + Spotify Newsroom page (HTML extract) → Merge → split → embed → **pgvector** table `spotify_docs` |
| `spotify-chat.json` | Chat Trigger → AI Agent (Gemini) + memory + `spotify_knowledge` vector-store tool |

## RAG settings
| Setting | Value |
|---------|-------|
| Sources | Wikipedia (Spotify article), Spotify Newsroom "Company info" |
| Chunking | Recursive character splitter, size 1000, overlap 200 → 88 chunks |
| Embeddings | `gemini-embedding-001` (3072 dims) |
| Vector DB | PostgreSQL + pgvector |
| Top-K | 4 |
| Chat model | Gemini 3.1 Flash Lite |

## Tests
1. *What subscription plans does Spotify offer?* → Free, Individual, Duo, Family, Student (source: Wikipedia) ✅
2. *How many podcasts and audiobooks?* → answered from both sources ✅
3. *What is Spotify's support phone number?* (not in sources) → "Sorry, I do not have this information in my sources." ✅ no hallucination

**Skills:** RAG pipeline design, chunking & embeddings, pgvector, grounding prompts, hallucination testing.
