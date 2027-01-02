# Amrit Raj

**AI/ML engineer building agentic systems that can be measured, tested and trusted in production.**

I came to AI from backend engineering, and I treat LLM applications like any other production system: explicit state, clear failure modes, access control, and tests that can block a release. My work covers LLM evaluation, agent orchestration, retrieval and real-time voice.

## Selected work

Built for employers, so the code is private and the details are generalised.

**Evaluation and release gates for LLM systems.** I owned an internal evaluation harness used for model selection and regression testing. It combined golden datasets curated from production traces, calibrated LLM judges and scoring of full agent trajectories, with CI gates to stop quality and safety regressions.

**Multi-agent sales platform.** I worked on a LangGraph workflow that takes leads from first contact to close: classification, enrichment, outreach by message, email and voice, and handoff to a person.

**Assistant over business data.** I built a router that sends analytical questions to SQL and everything else to hybrid search with re-ranking. Access is scoped to the user, and actions such as sending email need confirmation.

**Real-time voice agents.** I built outbound calling workflows with streaming speech, per-call state, turn-taking and transfer to a human.

## How I design these systems

- **Numbers come from queries, not from the model.** If an answer contains a figure, it should come from executed SQL.
- **Score the path, not only the answer.** An agent can reach the right result through steps you would never want repeated.
- **Enforce permissions at retrieval.** A prompt is not an access-control layer.
- **Make handoff part of the design.** Confirmation steps and human review belong in the workflow from the start.

## Open source

- **[PyVista](https://github.com/pyvista/pyvista/pull/9711):** re-enabled six plotting tests on macOS that had been skipped because of an old CI problem.
- **[pointblank](https://github.com/posit-dev/pointblank/pull/1008):** `Schema(tbl=...)` now accepts CSV and Parquet paths, GitHub URLs and database connection strings, not only loaded tables.

## Tools I use most

- **Agents and evaluation:** LangGraph, LangSmith, LLM-as-judge, tool calling, structured outputs
- **Retrieval:** Qdrant, BM25, re-ranking, text-to-SQL
- **Backend:** Python, FastAPI, Pydantic, PostgreSQL, Redis
- **Voice and infrastructure:** Twilio, WebSockets, Docker, AWS, GitHub Actions
