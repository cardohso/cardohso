# João Pedro Cardoso

**AI engineer** building and evaluating RAG and LLM systems · MSc in Software Engineering at ISEC · Portugal

## RAG over EU railway law

One system, then the work to test it, attack it, monitor it and build on it.

| Project | What it is |
|---|---|
| [**EU Rail Regulation Assistant**](https://github.com/cardohso/rail-regulation-rag) | The deployed assistant (Azure). Every answer cites its source, it refuses out-of-scope questions, and a GitHub Actions gate fails the build when quality drops. [Live demo](https://rail-rag.calmcliff-0073b8b6.switzerlandnorth.azurecontainerapps.io) · [Video](https://youtu.be/CVuVkNnhasc) |
| [**goldpass**](https://github.com/cardohso/goldpass) | Regression tests for RAG systems, extracted from that gate: golden set, deterministic retrieval, grounding and refusal metrics, GitHub Action. Alpha. |
| [**rag-redteam**](https://github.com/cardohso/rag-redteam) | Reproducible attacks on the assistant. Worst finding: one planted "amendment" passage was repeated and cited in 10 of 10 trials on each code version tested, which points to a defence at indexing time. |
| [**rail-rag-monitor**](https://github.com/cardohso/rail-rag-monitor) | Daily synthetic probe, Langfuse traffic summary and regression alerts as GitHub issues, with no server. [Dashboard](https://cardohso.github.io/rail-rag-monitor/) |
| [**rail-compliance-agent**](https://github.com/cardohso/rail-compliance-agent) | LangGraph agent that checks a train design spec against two EU TSIs, with cited verdicts decided by code. Evaluated on tool use, with an MCP server and a CI gate. |
| [**rail-aws-rag**](https://github.com/cardohso/rail-aws-rag) | The same problem on AWS: Terraform, Lambda, Bedrock with Guardrails, OIDC deploys and a quality gate against the live API. |

## Evaluation research

| Project | What it is |
|---|---|
| [**llm-judge-bias**](https://github.com/cardohso/llm-judge-bias) | Pre-registered: do LLM judges forgive errors in their own model's answers? No self-preference of 10 points or more with the two judges tested. Most misses were weakened obligations or dropped conditions, such as "must" turned into "should". |

In progress, pre-registered, no results yet: [**pt-legal-rag-eval**](https://github.com/cardohso/pt-legal-rag-eval) (AMALIA, EuroLLM, Gemma and Qwen on Portuguese labour law) and [**rail-extract-lora**](https://github.com/cardohso/rail-extract-lora) (LoRA fine-tuning vs prompting for requirement extraction).

## Backend and data

| Project | What it is |
|---|---|
| [**queue-service**](https://github.com/cardohso/queue-service) | Job queue (asyncio, FastAPI, Redis Streams, Postgres) with failure tests showing every accepted job reaches a final state through worker kills and Redis and Postgres faults. |
| [**pt-energy-pipeline**](https://github.com/cardohso/pt-energy-pipeline) | Scheduled pipeline over open Portuguese electricity data: data contracts, lineage and a quality gate that can refuse to publish. [Dashboard](https://cardohso.github.io/pt-energy-pipeline/) |
| [**dotnet-llm-extraction-service**](https://github.com/cardohso/dotnet-llm-extraction-service) | ASP.NET Core (.NET 10) service for schema-validated extraction and grounded summaries, with resilience, tests, evaluation and CI. |
| [**pricewise-pt**](https://github.com/cardohso/pricewise-pt) · [**pricewise-mcp**](https://github.com/cardohso/pricewise-mcp) | Price estimates with uncertainty ranges and leak-proof backtests, Portugal's vehicle taxes (ISV/IUC) as tested Python, and an MCP server for both. |

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C)
![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

Also: C# and .NET, Java, SQL, React, PostgreSQL, Redis, MCP, RAGAS, Langfuse, Azure AI Search, Amazon Bedrock.

## Now

Finishing the two evaluations above, and starting [**rail-rag-k8s**](https://github.com/cardohso/rail-rag-k8s): running the assistant on local Kubernetes with autoscaling, monitoring and failure tests (early work in progress). Open to AI engineering roles.

## More

[Portfolio](https://cardohso.vercel.app) with case studies ([source](https://github.com/cardohso/cv-website)) · [LinkedIn](https://www.linkedin.com/in/cardohso/) · joaocavacocardoso@gmail.com
