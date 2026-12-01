# AI-HAS: AI-Powered Enterprise Helpdesk & Workflow Automation System

Capstone project for Applied Generative AI for IT Solution Development.

Team: Ethan Alcala, Aljo Martisano, Armon Remaldora

**Live demo:** https://esteff13.github.io/AI-HAS-Capstone/

AI-HAS is an IT helpdesk chatbot. It answers employee questions only from an IT knowledge base (RAG) and cites its source, takes actions through LLM function calling (password reset, software access, ticket creation), blocks prompt-injection attempts, redacts personal data, and hands unsure or unsafe requests to a human agent.

## Run it

It is a single-file web app. Open `index.html` in Chrome, or use the live demo link above.

To use the real AI:

1. Get a free Gemini API key at https://aistudio.google.com/apikey
2. Open the **Settings** tab, paste the key, click **Load my models**, choose a model, click **Save**.
3. Open the **Knowledge Base** tab and click **Index with Gemini embeddings**.

The key stays in your browser and is only sent to Google's Gemini API. It is never stored in this repository.

Without a key the app runs in offline demo mode (keyword search and rules, same guardrails and actions).

## Features

- Customer chat widget and agent inbox with human handoff
- Knowledge base manager with hybrid retrieval (Gemini embeddings plus BM25) and citations
- Function calling: `reset_password`, `request_software_access`, `create_ticket`, `escalate_to_agent`
- Guardrails: prompt-injection filter, PII redaction, role-based access control
- Webhook event log, with optional POST to n8n or Make
- Dashboard with KPIs and a built-in test suite

## Docs

- `docs/AI-HAS_Capstone_Documentation.docx` / `.pdf`: project documentation
- `docs/AI-HAS_Capstone_Presentation.pptx`: slides
- `docs/AI-HAS_Team_Brief.md`: demo script, Q&A and technical context

## Limits

Browser-only prototype. Data is stored in the browser. Password reset and Jira ticketing are simulated.
