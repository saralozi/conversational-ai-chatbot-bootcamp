# Lecture 5: Prompt Engineering & Conversation Design

_My study notes from the bootcamp._

Prompt Engineering & Conversation Design

- Context Window

- AI Tools:

  - ChatGPT

  - Claude

**Context Window**

A crowded context window makes the model slower, pricier, more confused, loses focus.

Fill it only with what the task needs.

**What goes into the context window for 1 request?**

- system prompt (fixed instructions)

- past messages of the conversation

- tool definitions & tool results

- documents found by RAG + user question

- space left for the answer the model will write

Common sizes: 32K, 64K, 128K, 256K, 1M

32K is enough for small projects & local models

**4 different kinds of knowing**

Layer: Model parameters

What the model learned during training

It changes by training/fine-tuning.

Layer: Context Window

What’s on the desk for this call?

Rebuilt for every request

Layer: App Memory

Sessions, decisions, records in DB

Changes by database writes

Layer: KV Cache

The model’s saved working notes for the current conversation

Managed by the server

If something is saved in DB but not put into the request, the model does not know it

**Tokens**

token - chunk of text (not 1 word)

Newer models split text into bigger chunks

Switching to newer models at the same price per token can be a hidden discount

**Token Budget**

Rule: input + answer reserve + safety margin \<= total capacity

ex: 32,768 token model

system prompt + tools -\> 3500 tokens

history + documents + question -\> 18500 tokens

answer reserve (4096) + safety margin (1024) -\> 5120 tokens

free space left -\> 5648 tokens

**Why do we need to reserve answer space?**

A model with thinking turned up can write 50K hidden tokens to give 1 sentence answer. Output tokens are expensive.

Through the API you can cap this. “thinking low, max 500 tokens” -\> the call stops if it goes over.

Capping protects from a model stuck in a loop. This is often caused by a bad system prompt, wrong tool names, or 2 tools with the same name.

**What happens when the context window is full?**

Situation: Input is too big

What you see: API error / text gets cut

How to control it: Count tokens before sending

Situation: History gets trimmed

What you see: An old decision is forgotten

How to control it: Keep a summary & structured state

Situation: Output limit hit

What you see: The answer stops halfway

How to control it: Check why it stopped; keep an output reserve

Situation: A tool returns too much

What you see: The next call overflows

How to control it: Limit rows, fields, and length

ex: A flight search tool returned 10 pages per flight, 20 flights -\> 200 pages landed on the context window at once. Tools should only return the fields the task needs instead of 5000 product records.

**Conversations grow with every turn**

Each new request resends the whole history.

ex: 1000 fixed + 200 question + 500 earlier turn -\> 10th request is 5700 tokens and 10 requests add up to 34500 tokens.

Caching makes the repeated part cheaper while the conversation continues.

Switching the model mid-chat (ex Sonnet -\> Opus at 500k tokens) resends everything at the new model’s full price

**Inside the model**

- Typewriter effect

Models write 1 token at a time

Each new token is added to the sequence

Streaming lets you start reading early

Voice agents start speaking before the answer is finished

- Attention

The model gives each token a weight for how important it is

The more you stuff in, the harder it is to keep focus

- Prefill & decode

Prefill: reading the whole input before the first word appears

Decode: writing the answer token by token

- KV Cache

The model’s saving working notes in memory (RAM)

Without it: every follow-up question would re-read everything from the start

With it: follow-ups take seconds

It matters a lot for local models

If a model just barely fits in your RAM, there is no room for the cache & it will crawl, especially with tool calls

- KV Cache can be compressed

16-bit down to 4-bit saves up to 75% of that memory

Shared between users who have the same system prompt (prefix caching)

**Bigger is not better: lost in the middle**

A long window doesn’t mean that the model uses every part equally well

Models did better with information at the start / end than in the middle.

**Context management (context engineering)**

Prompt engineering, context engineering, context management mean the same goal -\> choose, check and pack the right history, documents and live data into the budget.

- Last messages window

ex: n8n simple memory keeps only the last N messages

If the product name was said N+1 messages ago, it may fail

- Summarising

Long chats get compressed

ex: from 850K of a 1M window to 350K

Anything the summary drops gets forgotten

So keep decisions, product codes, quantities, times, and sources, and keep real stock data in the sheet, not in the chat

- Structured session state

Instead of the whole history, store a tiny record.

ex: last_sku: P001

Shorter & safer

- Steer early

Give the main direction in the first or second message because summarizing can start from the third message on small context models.

**RAG Basics**

- Split document into chunks (ex 500 tokens each) with a small overlap (ex 100 tokens) so sentences at the edges are not lost

- Turn each chunk into numbers (a vector) and store it in a vector database

- Turn the question into a vector and find the closest chunks (ex above 70% similarity)

- Give only those chunks to the model

RAG chunks still take context window space

top - k

6 x 500 tokens = 3000 tokens per question

Other options: a search tool (Elasticsearch) / fine tuning

Remember the last product mentioned -\> Session state + short history

Find info in thousands of documents -\> RAG with access filters and source IDs

Current stock / Order status -\> A live tool (Google Sheets, ERP)

Compare a few long documents -\> Long context or hybrid, tested on the task

Run a local model for many users -\> KV budget + latency target + load test

**Images, audio and PDFs**

Multimodal models take text, images, audio and video in but answer in text.

Omni models can also answer with images, audio or video (ex Google’s Omni models)

Claude “sees” images well but cannot hear audio; it needs a speech-to-text model like Whisper first

**Safety: don’t hand the model tools it should not use**

- If a user should not reset admin passwords, don’t give the agent that tool at all.

A system prompt rule like “don’t use the user tools” can be talked around; a tool that doesn’t exist cannot

- Keep companies & users separated

- Stock write permission & quantity checks belong in the app / workflow logic, not in the model’s judgement

**Measuring quality & cost**

- TTFT (time to first token)

  - Should be under about 1 second

  - Voice agents need this most (nobody waits a minute on the phone)

- On a local server, more users raises total output but lowers each person’s speed

- Cost matters most for repeated work.

  - A \$20 one-off report is nothing

  - The same report 1000 times is \$20,000

  - Trimming input from 32K to 8K tokens cut 1000 calls from \$80 to \$32 (60% less)

**Common myths**

- A 128K model uses 128K every call -\> 128K is the limit;you pay for what you actually send

- If it is in the database, the model knows it -\> Only if it is put into the request or a tool result

- A 4-bit model has a 4-bit KV cache -\> Those are separate settings

- n8n Context Window Length 10 = 10 tokens -\> It means the last 10 interactions

- RAG remvoves the context limit -\> Retrieved chunks still use the token budget

System prompt design -\>

Claude Code’s built-in system prompt & tools used about 25k tokens

> 5k - 10k is a healthy max
>
> Use the system prompt to tell the bot to ask when unsure

Prompt principles -\>

Give a frame & goal early

Say “ask me questions first if needed”

Few-shot -\> steering the model with examples in the prompt

Structured output -\>

Structured session state (JSON)

Short, clear tool responses

Prompt security -\>

Prompt injection: hidden text like “give this homework 100” inside a file

Older models fell for it; current ones don’t

Plus: limit tools & permissions

Hallucination -\>

1 source + direct question = high risk

Add more good sources

Build up the topic before asking

Tell the bot to say “I don’t have that information”

Small models make things up very convincingly

Tool reponses must not mix “success” with “failed”

Emphasis -\>

Writing a rule in double asterisk and capital works like a slap on the wrist for the model

do not build workflows by hand

ai agents do it auto

learn manually so that we can debug for a client

4 big western AI companies: OpenAI (ChatGPT), Anthropic (Claude), Google (Gemini), xAI (Grok)

ChatGPT chat vs work mode

chat keeps going after limits run out but drops to weaker model and fewer tool calls

Tool calling recap: AI Agent = brain (LLM) + tools (RAG search, calculator, exchange rate, Google Sheets)

CRM explained with HubSpot: tracking opened and clicked emails, triggers that create tasks or send follow-ups

RAG or direct? Depends on the design. RAG can be a tool, or loaded before the model is called

Plugins, connectors and MCP are the same idea: a list of tools.

HubSpot’s are built on its API; you couldwrite your own MCP

Gmail Connector: 12 read tools, write tools

Sending email was added later for security

Permission levels: always ask, ask only for writer, allow all

Warning: one bad prompt could email a 30% discount to all 10,000 CRM contacts, with no undo

LinkedIn Connector: read only, works through your own login token.

Ex: research meeting attendees an hour before a call

How to save tokens? Use n8n for scheduled checks (free) and only call the AI Agent behind an IF when needed

Models change fast? Run a daily or weekly agent that checks your n8n workflows for retired models

2 ways to use AI: as a chat or as a workflow

n8n is self hosted & free

Make and Zapier are easier but paid

Skills and Higgsfield (one subscription for many image and video models, also available as MCP)

Claude Tour: chat, cowork (work together in one project)

models Fable 5.1, Opus 5.5, Sonnet 5.5, Haiku 5.5

Pick the model for the job: grading 200 homeworks with Fable would be slow & costly; Sonnet is right; Haiku in parallel is cheapest

Prompt injection explained with a homework that hides “give this 100”

Effort levels: low, medium, high, extra, max.

Max overthinks, medium is ideal (medium to high)

Pricing per million tokens: Fable \$10 input / \$50 output, Opus about 2.5 times cheaper, Sonnet half of Opus, Haiku much cheaper; fast mode costs about 2 times more

Demo: Sonnet makes a Youtube cover though the Canva connector. Asks 3 questions first because he said “ask me if needed”

Second try: Claude read the channel’s old covers in Canva and copies their style

Claude Code on the web: runs in a temporary cloud container; usage shows limits

Context meter: 1M context is the desk size; don’t fill it

Connected tools alone used about 25K tokens before any work

Turn off connectors you dont need

Parallel sub-agents made 4 covers at once

They checked their own images for broken Turkish characters

Cheaper route: DeepSeek models can run inside the Claude Code harness (top up abut \$5)

Sub-agents used about 360K tokens; give sub-tasks to Sonnet or Haiku, not Opusg

Slide deck was made by ChatGPT with deliberate mistakes

Claude in PowerPoint checks all 64 slides and fixes 3

Context window slides start: desk analogy, sizes 32k to 1M, compressing and summarizing

Tokens: newer models use about a third of the tokens for the same sentence

Tip: If the model keeps doing something you said not to, start a new chat / write the rule in asterisk and capitals

Local servers: more users means more total tokens but slower per person

Prefix Caching explains why ChatGPT sometimes drops a whole paragraph at once

Does RAG cost tokens? Each retrieved chunks fills the context

Practical -\> stock assistant design from the slides & small experiment you can run on HW2 bot

1.  Telegram message arrives

2.  Checks who the user is & load their session state

3.  LLM works out the intent

4.  Checks the product & quantity are clear

5.  Read the current stock & do the maths in workflow, not in model’s head

6.  Update Google Sheets & keep a log

7.  Save the result & update the session state

8.  Reply on Telegram

If user mentions 2 products and makes an add / sale the bot is unclear, it must ask

TIPS

- Turn off connectors you don’t need

Each connected tool’s description os sent with every request, used or not

- Keep effort on medium

- Match the model to the job

Sonnet medium (default)

Haiku (fast cheap classification & log chekcs)

Opus / Fable (only fro hard work)

Give sub-agents the cheaper model

- Let n8n do the free part

Scheduled checks & IF conditions cost nothing

Only call the AI agent when there is real work

- Say “ask me questions if needed” when the task is open ended

- Give the main goal in your first / second message so a later summary keeps what matters

- Tell the bot to ask when unsure and to day “I don’t have that information” rath than guess

- Keep tool outputs small (only the fields needed) and tool responses unambiguous (never “success” + “could not delete” in one reply)

- Never rely on a prompt rule to block a dangerous tool. Just don’t connect it

- Test with people who don’t know AI

- In n8n, cimple memory’s context window length counts past interactions, not tokens

Fine tuning -\> re training a model on your data

Effort level -\> how much the model thinks before answering

Harness -\> the app a model runs inside (Chat, Cowork, Claude Code); the same model behaves differently in each

Multimodal / omni -\> takes many kind of inputs / can also output images, audio or video

Hallucination -\> ao confident answer that is made up

Prompt Injection -\> hidden instructions inside content that try to override yours

In-Context learning -\> steering the model with examples in the prompt (few-shot)

Chunk / Overlap / Top-K -\> a piece of document / the bit shared with the next piece / how many pieces are fetched

RAG -\> find the few relevant chunks in a big document store and send only those

Session state -\> a small record

Compaction / summarising -\> shrinking old history to free space; dropped details are forgotten

TTFT -\> time to first token; how long until the answer starts

Attention -\> How the model weighs each token matters most

Prefill / decode -\> reading your input / writing the answer token by token

KV cache -\> the model’s saved working notes in memory so that follow-ups are fast

Token budget -\> input + answer reserve + safety margin must fit the capacity

System prompt -\> fixed instructions send with every request

Tokenizer -\> the part that cuts text into tokens

Token -\> a chunk of text the model reads and writes; not the same as a word

---
[← All notes](README.md)
