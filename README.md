# AI-Powered Multi-RAG Search, Conversations & Support Platform

**Product Manager:** Rahul Sharma  
**Live Prototype:** [Launch DevHub Prototype](https://ai-devhub-search-convos.vercel.app/)  
**Portfolio & Case Studies:** [v0-rahulsharma.vercel.app](https://v0-rahulsharma.vercel.app)  

---

## Product Vision
Deliver a secure, personalized, and conversational AI platform inside an Internal Developer Portal (**DevHub**) that enables engineers to search across fragmented tools (JIRA, Confluence, GitHub, BitBucket, CI Pipelines, API Docs), find cited answers, converse, and resolve support issues without context switching.

---

## Key UX & Product Flows
* **Unified IDP Entry Point (DevHub):** Surrounds search with real-time developer context—active apps, CI pipelines, OOSLA bugs, stories/tasks, and sandboxes—so queries are grounded in what the engineer is actively working on.
* **Source-Attributed Typeahead (`% Match`):** Real-time typeahead suggestions displaying source provenance and confidence `% match` scores so developers can jump straight to a result or hit `Enter` for synthesis.
* **AI-Synthesized Results Page:** Combines ranked search results with a cited, traceable AI summary grounded in retrieved enterprise documents.
* **Contextual "Ask Follow-up" Conversations:** Multi-turn conversational drawer with session memory, allowing developers to refine queries without losing context.
* **Embedded SRE Support Agent:** Task-oriented workflows for ticket creation, auto-resolution, and summarization directly from the search experience.

---

## Core Capabilities & Reference Architecture

| Area | Details |
| :--- | :--- |
| **Search Modes** | Semantic, keyword, in-context, and multi-turn conversational search |
| **Multi-RAG Ranking** | Retrieval-Augmented Generation weighted by Business Unit (BU) and user role |
| **Indexed Sources** | 26+ enterprise systems (JIRA, Confluence, GitHub, BitBucket, runbooks, tickets, Databricks support data) |
| **Reference Stack** | AWS OpenSearch (Vector DB), Mistral 7B LLM, Databricks |
| **Hybrid Deployment** | LLM and vector search hosted in AWS; sensitive enterprise data retained on-prem |

---

## Enterprise Compliance & Guardrails
* **Access Control:** Role-Based (RBAC) and Business Unit (BU) permission enforcement at retrieval time
* **Data Privacy:** Automated PII redaction and data masking
* **Trust & Traceability:** Inline cited answers linked directly to source documents
* **Governance:** Full audit logging, model versioning, and prompt safeguards to mitigate hallucinations

---

## Success Metrics & PDLC Approach
* **Retrieval & Answer Quality:** Precision & Recall, Answer Accuracy, Hallucination Rate, Query Reformulation Rate
* **Engagement & Efficiency:** Click-Through Rate (CTR), Dwell Time, Q&A turns to "Aha" moment, Information Discovery Time
* **Support Impact:** Ticket Deflection Rate, Support Response SLA, Mean Time to Resolution
* **PDLC Execution:** Discovery (user interviews) → MVP (semantic RAG + BU filter) → Scaling (session memory + SRE workflows) → Guardrails & Evals (`top-k` tuning) → Phased BU/Region Rollout

---

## Tech Stack (Prototype)
* **Prototyping:** Built with [v0 by Vercel](https://v0.dev) (also explored in Lovable & Builder.io)
* **Frontend:** Next.js, TypeScript, Tailwind CSS
