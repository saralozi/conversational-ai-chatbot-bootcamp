# 03 · Human-in-the-loop AI email assistant (Week 2)

Reads new Gmail messages, decides if they need a reply, drafts one, and **asks me on Telegram before sending**.

**Flow:** Gmail Trigger → Edit Fields (from, subject, body) → **AI Agent** (Gemini, with a fallback model) → structured output `{needs_reply, reason, summary, draft}` → If needs reply → Telegram *send and wait for approval* → Gmail reply → Telegram confirmation.

**Why human-in-the-loop:** the AI drafts, a person approves. Nothing is sent without a click.

**Skills:** Gmail & Telegram integration, prompt design for classification + drafting, structured output, approval flows, fallback models.

**Setup:** Gmail, Telegram and Gemini credentials; set `YOUR_TELEGRAM_CHAT_ID` and replace `[Your Name]` in the agent prompt.
