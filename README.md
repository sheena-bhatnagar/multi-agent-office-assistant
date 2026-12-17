# Multi-Agent Office Assistant | Azure AI Foundry

2 Agents in one system: Email-Assistant + Docs-Assistant

## Email-Assistant
- Summarizes emails in 3 points
- Drafts professional replies
- Saves time in daily office work

## Docs-Assistant
- Answers only from uploaded docs using File Search + citations
- No hallucination, only source-based answers
- If answer not in docs, it says "Not found in documents"

## How It Works
1. User selects agent: Email or Docs
2. Email Agent: Paste email → Get 3-point summary + draft reply
3. Docs Agent: Upload doc → Ask question → Get answer with citation

## Tested Results
- Email summary: Clear 3-point summary in seconds
- Docs Q&A: Correct answer with source citation every time

## Tech Used
- Azure AI Foundry
- Multi-Agent System
- File Search, RAG, Embeddings
- Prompt Engineering
