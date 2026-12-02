---
title: WorkStory AI
description: >-
  Turns my pull-request history into a searchable engineering portfolio I can
  ask questions, with answers that cite the exact projects and PRs behind them.
  Includes interview prep from a job description. Runs fully locally.
tags: [Python, FastAPI, PostgreSQL, pgvector, RAG, Ollama, Next.js, TypeScript, pytest]
github: https://github.com/aayushi-nimbly/workstory-ai
date: 2026-12
pinned: true
---

## What it does

Hundreds of pull requests say a lot about what an engineer has done, but nobody can remember
them all. WorkStory AI groups PRs into the projects behind them and stores each project as
structured data: contributions, decisions, trade-offs, challenges and outcomes. You can then
browse it or ask it questions in plain English.

- **Experience library.** Projects with their skills and decisions, filterable by skill,
  category, complexity, or *hands-on only*.
- **Experience assistant.** Ask *"Have I worked on database migrations?"* and get an answer that
  cites numbered evidence, labelled *backed*, *partly backed* or *not enough evidence*.
- **Honest about involvement.** Every skill records how it was used: implemented, collaborated,
  modified, used, discussed or mentioned. *"Have I used Kafka?"* gets *only discussed, not used*.
- **Interview prep.** Paste a job description, pick a role or choose one of your projects. You get
  your coverage of each requirement, likely questions with follow-ups, and answers labelled
  *experience-backed*, *partially backed* or *knowledge-based*.

Everything runs locally: PostgreSQL with pgvector for search, and Ollama for embeddings and
answers. Real experience data never leaves the machine.

## How it works

### Extraction

A small kit fetches my authored PRs with the GitHub CLI, an LLM turns them into PR records and
then projects following fixed prompts, and the result is assembled into one JSON file checked
against a schema. That file is the only contract with the app, so the app never depends on how
the data was extracted.

### Retrieval

- **Chunks follow the data's structure:** one per project section (overview, each decision, each
  challenge, outcomes, skills) and one per PR, each repeating its project name so it stands alone.
- **Embeddings are incremental.** Each chunk stores a content hash, so re-importing only
  re-embeds what changed.
- **Hybrid search.** Vector search, PostgreSQL full-text search and a tag match are merged with
  Reciprocal Rank Fusion, so their very different scores never need normalising. The tag match
  maps interview vocabulary to the data's own words, such as *infrastructure as code* to
  Terraform.

### Grounded answers

The model sees labelled evidence (`E1` to `E8`), must cite every claim and replies in a JSON
schema. The backend then checks the reply instead of trusting the prompt: citations to unknown
evidence are dropped, a claim of support without valid citations becomes *not enough evidence*,
and a plain "No" never counts as experience.

Questions about the whole portfolio, such as *"What is my most complex project other than X?"*,
can't be answered from a handful of similar chunks. These are detected and handled differently:
code filters the projects first, list questions are answered straight from the data, and
judgement questions go to the model with one line per project.

### Interview prep

Coverage of each topic is decided by code, not by the model: a known skill and how directly it
was used, then mapped interview terms, categories, technologies that literally appear in the
work, and finally semantic similarity with thresholds measured on real data. Answer labels come
from that evidence, and a *knowledge-based* answer is rejected if it claims personal experience.

## Measuring it

Retrieval and answers are measured with a labelled question set, not eyeballed. On my own data
(about 870 PRs, 44 projects, 60 questions):

| Search mode | Hit@5 | Recall@5 | MRR |
|---|---|---|---|
| Vector only | 0.91 | 0.71 | 0.78 |
| Keyword only | 0.89 | 0.73 | 0.74 |
| Hybrid | 0.93 | 0.75 | 0.86 |
| **Hybrid + tag match** | **0.98** | **0.80** | **0.90** |

The full assistant answered 42 of 44 specific questions and all 8 whole-portfolio questions, and
correctly refused all 8 questions with no answer in the data.

The evaluation drove real fixes:

- The first interview-prep run on real data made **4 false experience claims out of 8**: for a
  Rust question, search still returned some TypeScript work, the model cited it as related, and
  the answer was labelled partially backed. Topics with no measured coverage now skip evidence
  entirely, which brought false claims to zero without losing any correct answers.
- Adding the tag match first caused a false claim: *"Have I built a GraphQL API?"* listed 19
  projects, because the generic word "API" matched a whole category. It now acts only on named
  skills and mapped terms.

## Design decisions

- **pgvector instead of a separate vector database.** One database for relational data,
  full-text and vectors, so filters and joins stay in SQL.
- **No LangChain or LlamaIndex.** The pipeline is small and every step is visible and testable.
- **Local models behind a provider interface.** Free, private and offline; tests use a
  deterministic fake, and a hosted model could replace Ollama without touching callers.
- **Code decides, the model writes.** A small model's opinion of its own grounding isn't trusted,
  so coverage and labels are computed from measured evidence.

## Stack

FastAPI, SQLAlchemy 2, Alembic, PostgreSQL 17 with pgvector and Pydantic on the backend, with
150+ pytest tests. Ollama runs nomic-embed-text for embeddings and llama3.1:8b for answers. The
frontend is Next.js 16 with the App Router and TypeScript. The repo includes a fictional sample
dataset, so anyone can try it without real data.
