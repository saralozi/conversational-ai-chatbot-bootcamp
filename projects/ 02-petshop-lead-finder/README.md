# 02 · Pet shop lead finder

A lead-generation tool: type a city and district, and it finds pet shops on Google Maps, then uses an AI agent to find a real contact email for each one.

![Workflow](workflow.png)

## How it works
1. **Form Trigger**: asks for city, district, a search term (e.g. "pet shop") and how many results to fetch.
2. **Edit Fields**: cleans the input (removes extra spaces, fixes capital letters).
3. **Apify Google Maps Scraper**: searches Google Maps and returns the shops it finds.
4. **Code (JavaScript)**: keeps only the useful fields (name, phone, website, address, Maps link) and removes duplicates.
5. **AI Agent (Gemini)**: for each shop, finds a contact email. It has two tools:
   - **HTTP Request**: reads the shop's website, especially the contact page
   - **Tavily**: searches the web when there is no website
6. **Structured Output Parser**: makes the agent always answer in the same shape: `email` + `source` (where it found it).
7. **Data Table (upsert)**: saves each shop. The Google Maps ID is the key, so running it again updates rows instead of duplicating them.

**Rule for the agent:** only return an email that was actually found in a source. Never guess. If none is found, leave it empty.

## What I learned
- Web scraping with Apify and cleaning data with a Code node
- Building an AI agent that uses tools (web search + reading web pages)
- Structured output, so the AI's answer can be saved straight into a table
- Stopping hallucinations: the agent must show the source of every email

## Tools used
n8n · Apify · Google Gemini · Tavily · n8n Data Tables

## Try it
Import `petshop-lead-finder.json` into n8n, add your own Apify, Gemini and Tavily credentials, and create a Data Table with the columns name, website, address, email, email_source, phone, maps_url and google_maps_id.
