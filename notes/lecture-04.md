# Lecture 4: LLM-Based Chatbot Development (part 2): Human-in-the-loop AI email assistant

_My study notes from the bootcamp._

**Self-Hosting n8n with Docker and Building a Human-in-the-Loop AI Email Assistant**

Use Gemini 3.1 Flash Lite for testing

The free tier allows 15 requests a minute & 500 a day

Pin the trigger’s data while building

Every test then uses the same email, so you do not wait for new mail or burn API calls

Turn on Simplify in the Gmail Trigger

‘unread only’ filter be careful

Gmail snipper is only ~100 ~200 characters

Set Telegram Parse Mode = HTML and switch off Append n8n Attribution

Give send-and-wait a short timeout (3-5 minutes)

Rename credentials

Get a chat ID with a Telegram trigger

Add both the localhost and the tunnel redirect URL in Google

Stop a container before deleting it

-\> An assistant that asks before it acts

LLM-based chatbot

- LLM (Large Language Model)

> The brain

- n8n

> The body
>
> It brings the text to the brain (a trigger) and carries the brain’s answer to the right place (Gmail, Telegram, etc.)

- Rules & structure keep the brain safe

> Clear system message, fixed answer format, a backup model, and a human approval step

\- \> Email assistant

Every minute it checks Gmail, lets Gemini decide if the email needs an answer, and sends the reply only after you press a button in Telegram.

Polling trigger (asking every minute)

System message -\> AI’s job description

User message -\> Prompt

Structured output parser: You give an example JSON; the AI must answer in exactly that shape

Fallback model

Send & Wait

After the Telegram step, \$json only holds the button result, so you must point back to where the email data lives.

\$(‘Gmail Trigger’).item.json.From

Trick to not get “Re:Re:Re:”

- Polling vs Webhook

Gmail Trigger is like you walking to the post box every minute.

Telegram Trigger is a webhook (like giving the postman your home address so he rings the bell the moment a letter arrives

- OAuth

Instead of giving n8n your Google password, Google gives n8n a visitor badge that only opens the doors you approved (Sheets, Gmail)

---
[← All notes](README.md)
