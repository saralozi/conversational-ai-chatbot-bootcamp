# 04 · Mini ERP stock bot on Telegram (Homework 2)

A Telegram bot for a small shop. Staff write messages in natural language (Turkish), e.g. *"5 adet kalem sattım, 10 defter geldi"*, and the bot updates stock in Google Sheets and logs the movement.

**Flow:** Telegram Trigger → If (only my chat ID) → **AI Agent** (Gemini + memory, structured output: list of actions) → read `products` sheet → JavaScript (match products, calculate new stock, block negative stock, build reply) → If should update → update `products` row + append to `movements` → Telegram reply.

**Design choice:** the LLM only *understands* the message; it never invents stock numbers. All maths and checks run in code against the real sheet.

**Skills:** intent & entity extraction, multi-action parsing, LLM + deterministic code, Google Sheets as a database, access control.

**Setup:** Telegram + Google Sheets + Gemini credentials; a sheet with `products` and `movements` tabs; set `YOUR_GOOGLE_SHEET_ID` and `YOUR_TELEGRAM_CHAT_ID`.
