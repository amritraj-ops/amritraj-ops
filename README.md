# Amrit Raj

**AI/ML engineer: agentic systems, LLM evaluation, RAG and real-time voice**

I build LLM applications that hold up in production. I have 3+ years of experience across AI and backend engineering, in real estate, fintech and business software. I work mostly in Python, and I care about evaluation: a prompt or model change should pass tests before it ships, like any other code.

📍 Gurugram, India · [LinkedIn](https://www.linkedin.com/in/amrit-raj-3b645127b/)

## What I do

| Area | What I've built | Tools |
| --- | --- | --- |
| **Agentic systems** | Multi-agent workflows with explicit state, tool limits and handoff to a person | LangGraph, LangChain, MCP, tool calling |
| **LLM evaluation** | Golden datasets, calibrated LLM judges, scoring of full agent runs, release gates in CI | LangSmith, GitHub Actions |
| **RAG and search** | Hybrid search with re-ranking, text-to-SQL, access limited to what each user may see | Qdrant, BM25, PostgreSQL |
| **Voice agents** | Real-time outbound calls with turn-taking, interruptions and transfer to a human | Twilio, LiveKit, WebSockets |
| **Backend** | Async APIs, caching, OAuth2 and role-based access, retries and error handling | FastAPI, Pydantic, Redis, Docker, AWS |

## Projects

### [Upstream Crew](https://github.com/amritraj-ops/upstream-crew)

A multi-agent system that takes a GitHub issue to a tested, reviewed patch. The agents do the work, code enforces the rules, and a person makes the decisions.

```mermaid
flowchart LR
    A[GitHub issue] --> B[Scout<br/>checks the rules]
    B --> C[Fixer<br/>reproduces the bug]
    C --> D{Person<br/>approves the plan}
    D --> E[Fixer<br/>writes the patch]
    E --> F[Verify<br/>with and without the fix]
    F --> G[Reviewer<br/>tries to break it]
    G --> H{Person<br/>decides}
```

- **Limited by design:** each agent gets only the tools its role needs, and nothing is edited before a person approves the plan.
- **Isolated:** code from real projects runs in containers without network access, inside a separate virtual machine.
- **Checked by code, not by the model:** every patch is tested three ways, so a new test must fail without the fix and pass with it.
- **Tested:** more than 900 automated tests, including hostile inputs.

`Python` `multi-agent` `MCP` `sandboxing` `Docker`

### [LinkedIn MCP server](https://github.com/amritraj-ops/linkedin-safe-mcp)

Lets AI agents publish posts through LinkedIn's official API, search public job listings and track applications in a local database. It never asks for a LinkedIn password or session cookie.

`Python` `MCP` `OAuth` `SQLite`

## Selected work

Built for employers, so the code is private and the details are generalised.

- **Multi-agent sales platform.** I worked on a LangGraph workflow that takes leads from first contact to close: classification, enrichment, outreach by message, email and voice, and handoff to a person.
- **Evaluation and release gates.** I owned an internal evaluation harness for model selection and regression testing, with CI gates that stop changes which lower quality or safety.
- **Assistant over business data.** I built a router that sends analytical questions to SQL and everything else to hybrid search. Figures come only from executed SQL, and actions such as sending email need confirmation.
- **Real-time voice agents.** I built outbound calling workflows with streaming speech, per-call state, turn-taking and transfer to a human.
- **Voice interview agent.** I built an agent that reads a job description and resume, asks adaptive questions, and scores the answers for the hiring team.
- **Document understanding.** I built a pipeline that extracts structured, validated data from documents and sends uncertain cases to a person.

## Open source

| Project | Merged contribution |
| --- | --- |
| [pointblank](https://github.com/posit-dev/pointblank/pull/1008) | `Schema(tbl=...)` now accepts CSV and Parquet paths, GitHub URLs and database connection strings |
| [PyVista](https://github.com/pyvista/pyvista/pull/9711) | Re-enabled six macOS plotting tests that were skipped because of an old CI problem |

## Skills

- **LLMs and agents:** LangGraph, LangChain, MCP, structured outputs, prompt and context engineering, guardrails, OpenAI, Anthropic, Gemini
- **Evaluation:** LLM-as-judge, golden datasets, agent trajectory evaluation, regression gates, red-teaming, LangSmith
- **Retrieval:** Qdrant, Pinecone, FAISS, BM25, re-ranking, embeddings, text-to-SQL
- **Voice:** Twilio, LiveKit, ElevenLabs, WebRTC, WebSockets, streaming speech
- **Machine learning:** PyTorch, scikit-learn, Transformers, LoRA and QLoRA fine-tuning, OCR
- **Backend and cloud:** FastAPI, Node.js, GraphQL, PostgreSQL, MongoDB, Redis, Kafka, Docker, AWS, GitHub Actions
- **Languages:** Python, TypeScript, JavaScript, SQL

**Education:** B.E. (Hons) in Computer Science, Chandigarh University, 2019
