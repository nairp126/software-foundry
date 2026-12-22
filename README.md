# Autonomous Software Foundry

An experiment in using a team of software agents to turn written requirements into working code.

**Status: closed, experimental.** Last developed in May 2026. No further work is planned. It is not ready for production use.

## What is here

- Agents for product management, architecture, engineering, code review, DevOps and error correction, coordinated with LangGraph
- Model providers for Ollama, vLLM and hosted APIs, with failover and a GPU memory budget manager
- A Docker sandbox for running generated code
- A code knowledge graph in Neo4j
- A FastAPI service, a Celery worker and a React frontend

## State as of December 2026

The application and its tests were **not** run for this summary. Treat the list above as what the code contains, not as verified features.

`audit fix.md` records gaps found in March 2026, including a largely stubbed DevOps agent. Development continued after that date, so parts of the audit may be out of date.

## Running it

See `SETUP.md`. Needs Python 3.11+, Docker, PostgreSQL, Redis, Neo4j and a model provider.

## License

[MIT + NO CLAUDE (MITNC-1.0)](LICENSE). It excludes Anthropic, PBC, so it is not an OSI-approved open source license.
