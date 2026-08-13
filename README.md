# -A retrieval-augmented (RAG) chatbot that answers employee IT-support questions strictly from an approved knowledge base — no made-up answers.

Flow / architecture
Chat (Chat Trigger) — Public chat endpoint (your link), running in streaming response mode.

IT Support Assistant (AI Agent) — The brain of the workflow. Its system prompt makes it a company IT Support Assistant covering password resets, account lockouts, email/VPN access, software requests, hardware issues, cybersecurity/phishing/MFA, and ticket response times. Key behavior rules:

Must always search the knowledge base first for every question.
Answers only from retrieved KB content — no outside knowledge, no invented policies.
If the KB has no answer, it says so and directs the user to the IT Service Desk.
Replies in the same language as the user (Arabic and English supported).
The agent is wired to four sub-nodes:

OpenAI Chat Model (gpt-5-mini) — the reasoning LLM.
Conversation Memory (buffer window, last 10 messages) — keeps chat context.
search_it_knowledge_base (In-Memory Vector Store, retrieve-as-tool) — the retrieval tool over memory key it_support_kb.
OpenAI Embeddings (text-embedding-3-small) — embeds queries for vector search.
Important thing to note
This chat workflow reads from an in-memory vector store (it_support_kb). That store is populated by its companion workflow, "IT Support KB - Ingestion" (currently unpublished). Because it's an in-memory store, the knowledge base only exists while the n8n process holds it — the ingestion workflow must run to load documents, and the data is lost on restart. If the assistant replies "I don't have that information," the likely cause is that the KB hasn't been ingested in the current session.

Want me to review the companion ingestion workflow too, or help make the knowledge base persistent (e.g. switch to a durable vector store)?



