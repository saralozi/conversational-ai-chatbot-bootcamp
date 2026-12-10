# 02 · Pet shop lead finder (Week 1)

Finds pet shops in a chosen city and district, then uses an AI agent to find a real contact email for each one.

**Flow:** Form (city, district, number of results, search term) → Edit Fields → **Apify Google Maps Scraper** → JavaScript cleanup (dedupe, join lists) → **AI Agent** (Gemini + Tavily web search + HTTP tool to read websites, structured output) → upsert into an n8n Data Table.

**Agent rule:** only return an email actually found in a source; never guess.

**Skills:** web scraping with Apify, AI agents with tools, structured output parsing, lead generation.

**Setup:** Apify, Gemini and Tavily credentials; create a Data Table for the leads.
