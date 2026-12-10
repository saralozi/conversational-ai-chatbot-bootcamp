# Lecture 1: AI Awareness & Practical Use

_My study notes from the bootcamp._

LLMs predict the next token. This makes them powerful but also prone to confident mistakes. A good prompt and a verification habit matter more than the tool you pick.

Nov 2022 -\> ChatGPT

1 million users in 5 days

100 million users in 2 months

\$581.7 billion in corporate AI investment in 2025

53% generative AI adoption

88% of organizations use AI somewhere, BUT only 6% are high performers with measurable profit impact

-\> How LLM works

- **Tokens**: The model reads pieces of words. Each token becomes a number

- **Context Window**: short-term memory of the model. (history, pasted documents, and your question) all must fit in the context window. When the window is full, the oldest part is forgotten. This explains the inconsistent answers in long chats. Break big tasks into smaller ones.

- **Hallucination**: The model predicts the most probable next token. It doesn't look up a source, so it can produce fluent, wrong text and rarely says “I don't know."

-\> The 6-part prompt

1.  **Role**: who the model is

2.  **Context**: background it doesn’t know

3.  **Task**: exactly what you want

4.  **Format**: structure of the output

5.  **Constraint**: length, tone, limits

6.  **Example**: a sample close to the result you want

**Extras**: ask it to think step by step & refine within the same conversation instead of starting over

-\> Verification Habit

Fluency is NOT accuracy

Hallucinations sound just as confident as facts.

Most common in numbers, names, and regulations.

Verify before anything goes outside.

- Ask for the source

- Cross-examine (rephrase the question / ask what can be wrong)

- Human review (on critical matters a model drafts and a human approves)

Never send an unverified legal interpretation or AI-generated article number to a customer; use AI only for first drafts & have legal confirmation.

-\> Corporate data security

- Public (free): Data can be processed by the provider. Use for personal & general tasks only. Never customer data, contracts, or code

- Enterprise License: Contractual data processing guarantee. Use for day-to-day work tasks

- On-premise / Local: Data never leaves the company’s servers. Use for regulated sectors. Highest security

Never paste phone numbers, national IDs, contract lists, consent records, unsigned contracts, source code, API keys, or server details.

-\> From prompt to workflow

Automation = a trigger + a chain of steps

---
[← All notes](README.md)
