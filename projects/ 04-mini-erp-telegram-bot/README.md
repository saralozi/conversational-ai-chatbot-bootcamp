# 04 · Mini ERP stock bot on Telegram (Homework 2)

A Telegram bot for a small shop. Staff write in everyday Turkish, e.g. "5 kalem sattım, 10 defter geldi", and the bot updates the stock in Google Sheets and logs every change.

![Workflow](workflow.png)

## How it works
1. **Telegram Trigger**: receives every message sent to the bot.
2. **If (access control)**: only my Telegram account may use the bot. Everyone else is ignored.
3. **AI Agent (Gemini + memory)**: understands the message and turns it into a list of actions. Each action has:
   - an intent: `query` (how many left?), `sale` (stock goes down), `add` (delivery or return, stock goes up) or `set` (set stock to a number)
   - a product and a quantity
   One message can hold several actions. Memory lets it understand follow-ups like "and how many are left?".
4. **Structured Output Parser**: makes the AI always answer in the same shape (a list of actions, or a question back if the message is unclear).
5. **Google Sheets (get rows)**: reads the real stock from the `products` tab.
6. **Code (JavaScript)**: does all the maths: finds the product, calculates the new stock, and refuses any sale that would make stock negative.
7. **If (should update?)**: questions and refused actions only get a reply. Valid changes go on.
8. **Google Sheets (update + append)**: saves the new stock in `products` and logs the change (before, after, quantity, original message) in `movements`.
9. **Telegram reply**: e.g. "Kalem: 20 → 15".

**Design choice:** the AI only understands the message. It never decides stock numbers. All maths and checks run in code against the real sheet, so the bot can't hallucinate stock.

## What I learned
- Intent and entity extraction: turning free text into clear actions
- Handling several actions in one message
- Combining an LLM (understanding) with code (exact calculations)
- Using Google Sheets as a simple database, with a log of every change
- Access control and business rules (no negative stock)

## Tools used
n8n · Telegram · Google Sheets · Google Gemini · JavaScript

## Try it
1. Create a Google Sheet with two tabs:
   - `products` with columns `sku`, `product_name`, `stock`
   - `movements` with columns `sku`, `quantity`, `before`, `after`, `status`, `source_text`
2. Import `mini-erp-bot.json` into n8n and connect your own Telegram, Google Sheets and Gemini credentials.
3. Replace `YOUR_GOOGLE_SHEET_ID` and `YOUR_TELEGRAM_CHAT_ID` (your Telegram user ID).
