# Lecture 6: RAG Fundamentals & Knowledge-Based Assistants

_My study notes from the bootcamp._

**RAG Fundamentals & Knowledge-Based Assistants**

- Retrieval-Augmented Generation (RAG) approach

- The concept of embeddings

- Vector Database structures

- Document preparation & chunking

- Developing assistants that provide answers based on organizational documents

PART 1

- ERP

- Databases

- API & MCP

- How an AI reaches company data

PART 2

- Assistant vs Agentic workflow

- When to pick each

PART 3

- Lovable Demo

- Hospital appointment system

- MediAI Chatbot (with RAG)

<!-- -->

- How AI reaches company data / systems?

ERP / CRM data is read through SQL, an object layer or API. Never by writing straight into tables

- What is an ERP?

Logo, Mikro, SAP, Odoo, IFS

Modules: purchasing, stock, production, finance, HR

Recipe-based manufacturing example (textile)

- Finance Module

Matching bank payments to invoices

AI help: first matching, accounting steps, payment reminders

- Databases behind ERPs

Oracle, MS SQL, PostgreSQL

- Relational tables

1 customer can sit in 4-10 tables

one-to-many

many-to-many

- API

A protocol is an agreed standard both sides follow

- Power BI

MCP cut 2-5 days report job -\> 20-30 minutes

- MCP vs API

MCP adds descriptions and metadata so that the model knows what each tool does

1 tool description costs about 300 - 1000 tokens

An ERP can have 200 - 300 endpoints

- Building ERP with AI is easy. Maintaining, backing up and securing it is the hard part. Moved from n8n workflow to a Claude Code assistant bcz it runs only 5-6 times a month. Learn the domain (ERP, CRM, go-to-market) so you can explain the architecture to AI

**PART 1—How AI reaches company data**

A company’s assistant is only as good as the data it can reach, and that data usually lives in an ERP.

ERP -\> Runs the business processes: purchasing, stock, production, finance, HR

Database -\> Stores the data in hundreds of linked tables

API -\> Moves data safely in & out, with fixed rules

MCP -\> Gives the AI a standard plug for those APIs with a description for every tool

- Why not write directly to the DB?

1 customer can be split across 4-10 tables. Writing directly can break the links between them.

- API vs MCP

An API only tells you the name, inputs, and output of a call.

ex: getCustomers, 20 per page

MCP adds plain-language descriptions so the model knows when and how to use it, and it can summarize long results.

- Cost Check (ROI)

If 1 question costs \$0.10 and you get 10,000 a month, it's \$1,000 a month.

Add setup cost, then ask whether the work saved is worth more.

Pick the cheapest model that can do the job.

- Privacy

Don’t put personal data or trade secrets into a personal \$20 plan.

Use a business account or the paid API, or a local model for hospitals and banks.

**PART 2 - Assistant or Agentic Workflow?**

- Assistant

Who starts it? -\> A person types a message.

Who decided the steps? -\> AI, using the tools you gave it

Human Role -\> Checks every result

Setup Cost -\> Low

Best For -\> Jobs that come a few times a month

Example -\> “Which 3 suppliers were most late this month?”

- Agentic Workflow

Who starts it? -\> A trigger (time, new email, low stock)

Who decided the steps? You design the flow in n8n. AI agents sit inside it.

Human Role -\> Approves only critical steps (human in the loop)

Setup Cost -\> High (build, test, optimize)

Best For -\> Jobs that repeat hundreds/thousands of times

Example -\> Stock falls below a limit -\> agent drafts a purchase order -\> manager approves

Run 10 times a month -\> make it an assistant

Run 1000 times a month -\> make it a workflow

**PART 3 - Lovable Demo**

“Lovable” -\> vibe coding

You describe an app in plain words, & it writes the code, database, and login for you.

Working at the hospital appointment site, admin panel, and chatbot for roughly 50 credits

- Modes

1.  Build -\> acts straight away

2.  Plan -\> asks questions & writes a plan first (use for big changes)

3.  Chat—only talks and costs no credits

- Behind the scenes

Lovable Cloud -\> Supabase

PostgreSQL + login, file storage, pgvector

- Warning

Fast is not the same as well-designed.

“Lovable” may stack features in a way that slows the app, and someone still has to maintain it.

- RAG (in Medi AI Chatbot)

RAG means that the bot looks things up in your own documents first, then writes the answer from what it found. The model doesn’t memorize the hospital’s address; it finds the right page and reads from it.

(indexing once) company pages -\> split into chunks -\> embedding model -\> pgvector table

user question -\> embed the question -\> find top-k chunks -\> chat LLM + rule (if found) answer + source (if not found) Say I don’t know

pgvector table connects with the find top-k chunks node.

Indexing runs once (and again when the documents change).

Both operations must use the same embedding model.

- Embedding

A model turns a piece of text into a long list of numbers (Medi AI: 768 numbers).

Texts with similar meaning get similar numbers.

- Vector Database

A table that stores each chunk with its numbers and can quickly find the chunks closest to a question

pgvector adds this to a normal PostgreSQL database.

- Chunking

Cutting documents into small pieces before embedding

If too big, the search is vague.

Too small -\> loses context

Overlap -\> Repeats a few characters between pieces so a sentence is not cut in half

- Top-K

How many of the closest chunks are handed to the LLM for each question?

- • The Medi AI “Reindex” button deletes everything and re-embeds all documents. With 1000-page files, that is slow and expensive. Better: store a hash (fingerprint) of each document and re-embed only the ones whose hash changed

Tips

- Don’t send fixed answers to the AI

If a button always gives the same reply, answer it with a rule. 1 cent per message becomes real money at 1000 users.

- Not everything needs AI

In Medi AI, collecting details was AI, but the final “confirm booking” step was not.

- Choose the model for the job

Not the most famous one

A cheaper model with good tool calling is enough for a chatbot.

- Read the plan before approving

- Ask questions in Chat mode (free) before asking Build mode to change anything

- Learn the domain

Know how ERP, CRM, and go-to-market work. You can tell the AI where each piece of information should come from: RAG, tool call, API

- Backups live somewhere else

A backup of the same server dies with the server.

The pgvector table size must match the embedding model.

2 different models in the RAG chatbot

ERP—software that runs a company’s processes

API—fixed way for 2 programs to exchange data

MCP (model context protocol) is a standard plug that lets an AI use tools and APIs.

RAG—(retrieval augmented generation)—look up your documents, then answer from them.

Embedding—List of numbers that represent the meaning of a text

Vector Database—Stores embeddings & finds the closest ones to a question

pgvector—PostgreSQL extension that turns it into a vector database

Chunk/Overlap—small piece of document/text repeated between 2 pieces

Top-K—How many closest chunks are passed to the LLM?

Supabase-hosted PostgreSQL with login, storage, and pgvector; Lovable Cloud runs on it.

Vibe Coding—Building software by describing it in plain language to an AI tool

ROI—Return on Investment: how long until a project pays for itself

---
[← All notes](README.md)
