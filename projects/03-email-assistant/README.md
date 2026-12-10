# 03 · Human-in-the-loop AI email assistant

An AI assistant that reads my new emails, decides which ones need a reply, writes a draft, and asks me on Telegram before anything is sent.

![Workflow](workflow.png)

## How it works
1. **Gmail Trigger**: checks the inbox every minute for new emails.
2. **Edit Fields**: keeps only what the AI needs: sender, subject and text.
3. **AI Agent (Gemini)**: reads the email and decides:
   - does it need a reply? (newsletters, ads and no-reply emails don't)
   - a short reason and a one-line summary
   - a polite draft reply in the same language as the email
   It has a **fallback model**: if the main Gemini model fails, a second one takes over.
4. **Structured Output Parser**: makes the AI always answer in the same shape: `needs_reply`, `reason`, `summary`, `reply_draft`.
5. **If**: emails that don't need a reply stop here.
6. **Telegram (send and wait)**: sends me the summary and the draft. I can edit the draft and press send, and the workflow waits for me.
7. **Gmail Reply**: sends my approved reply in the same email thread.
8. **Telegram**: confirms that the reply was sent.

**Why human-in-the-loop:** the AI drafts, a person approves. Nothing is sent without my click.

## What I learned
- Connecting Gmail and Telegram to n8n
- Writing a prompt that both classifies emails and drafts replies, without inventing facts
- Structured output, so the AI's answer can drive the next steps
- Human-in-the-loop approval for risky actions, like sending an email
- Fallback models for reliability

## Tools used
n8n · Gmail · Telegram · Google Gemini

## Try it
Import `email-assistant.json` into n8n, connect your own Gmail, Telegram and Gemini credentials, replace `YOUR_TELEGRAM_CHAT_ID` with your chat ID, and replace `[Your Name]` in the AI Agent's system prompt with your name.
