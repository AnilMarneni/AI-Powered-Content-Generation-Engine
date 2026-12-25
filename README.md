# AI-Powered Content Generation Engine

Template-driven content generation app built during the **Infosys Springboard AIML Internship (Dec 2025 – Feb 2026)** by a 7-member team.

## What it does

Generates four types of content from a topic input through a Streamlit UI:

- LinkedIn post
- Email
- Ad copy
- Blog introduction

## How it works

```
Streamlit UI (frontend/app.py)
  → prompt templates (templates/content_templates.py)
  → prompt builder (backend/prompt_builder.py)
  → content engine (backend/content_engine.py)
  → LLM client (backend/llm_client.py) — Google Gemini Flash (models/gemini-flash-latest)
```

Each content type has its own prompt template, so tone and structure stay consistent per format while the topic changes.

## My contribution (Anil Marneni)

- Bulk request handling and prompt optimization, with personalization features, as part of the 7-member team.
- Per internship reporting, prompt optimization and bulk handling reduced generation latency by ~25% and improved overall performance by 35–40%. *(Figures as reported during the internship; the public code snapshot here is the template-driven core.)*

## Run locally

```bash
pip install -r requirements.txt
# set your Gemini API key in .env (never commit it)
streamlit run frontend/app.py
```

## Notes

- `docs/llm_comparison.md` records the team's model evaluation (GPT-4o was the preferred option on quality); the shipped code uses Gemini Flash for API availability and cost. The client is isolated in `backend/llm_client.py`, so swapping providers is a one-file change.
