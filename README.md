<h1 align="center">Hi, I'm Siddhant Jain 👋</h1>
<p align="center">
Generative AI engineer building <b>retrieval, caching and guardrails</b> for LLM apps, and measuring whether they work
</p>

---

## About me

I'm a **Generative AI Engineer at Accenture** (Data and AI capability team), with 4 years in IT. At work I build Azure-based GenAI backends and agentic RAG pipelines.

In my own projects I try to answer one question per project **with numbers**: does this technique actually help, what does it cost, and where does it break? Each project below has an evaluation, tests and a live demo or run steps.

I work with LangGraph, LangChain, MCP, RAG and Azure OpenAI.

---

## Tech stack

<p>
<img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-005571?logo=fastapi"/>
<img src="https://img.shields.io/badge/LangChain-0B3C5D"/>
<img src="https://img.shields.io/badge/LangGraph-1F2937"/>
<img src="https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white"/>
<img src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white"/>
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white"/>
</p>

---

## Featured projects

### 1. Semantic Cache Assistant
**Question:** can a semantic cache cut LLM calls without returning wrong answers?
**Stack:** Python, FastAPI, Redis vector search, Streamlit, Groq

- A support assistant that answers repeated questions from a cache keyed by meaning, not exact text, and calls the LLM only on a miss.
- Compared cosine-distance thresholds from 0.15 to 0.50 on a small labelled set with hard negatives, then chose 0.25 to prefer fewer wrong cache hits. The set is small, so this shows the method, not production performance.
- Falls back to an in-memory search when Redis is not available.

[Live demo](https://semantic-cache-assistant.streamlit.app) · [Code](https://github.com/siddhantjain603/semantic-cache-assistant)

---

### 2. Hybrid RAG Assistant
**Question:** which retrieval strategy actually works better, and at what cost?
**Stack:** Python, FastAPI, BM25, dense embeddings, RRF, cross-encoder reranking, Streamlit, GitHub Actions

- Compares 8 retrieval variants on two corpora (a custom set and BEIR SciFact) with Recall@5, MRR and nDCG, on a test split that was run once.
- Finding: **no single strategy wins on both.** On the custom corpus, reranking lifts MRR@5 from 0.66 to 0.81 for about 70 ms more. On SciFact, a dense model alone beats the hybrids on MRR.
- Answers with citations, says so when the documents do not contain the answer, and falls back to another model when an LLM call fails.
- 176 tests, linted, runs in Docker.

[Live app](https://hybrid-rag-assistant-hyaxgv8qxu46pl5dwygczz.streamlit.app/) · [Code](https://github.com/siddhantjain603/hybrid-rag-assistant)

---

### 3. Resume Guard
**Question:** how much does each defence layer reduce successful prompt-injection attacks, and what does it cost in wrongly blocked resumes?
**Stack:** Python, FastAPI, Pydantic, Groq, Gemini (attacker), Streamlit, pytest

- Resumes are untrusted input: they can hide instructions and they contain personal data. The parser masks PII, runs an injection guard, and validates the model output against a schema.
- Built a red-team harness with template and LLM attackers, and five defence levels (L0 to L4) to compare.
- On a template red team (`gpt-oss-20b`), the undefended level was broken in 4 of 4 campaigns and the full defence in 0 of 4. An adaptive Gemini attacker broke two of them before I added fixes, so I report it as a limit: rule-based guards chase patterns.
- Evaluation is on 90 synthetic resumes with a frozen dev/test split and bootstrap confidence intervals. No real resumes.

[Live demo](https://resume-guard-vew7bvswtwgqi2naqmhwbq.streamlit.app/) · [Code](https://github.com/siddhantjain603/resume-guard)

---

## Also building

**apply-agent**: a job-application helper that ranks jobs against a resume and writes **drafts only** (it never sends an email). It is built and tested with a scripted model, and not yet evaluated with a real one. [Code](https://github.com/siddhantjain603/apply-agent)

---

## Interview notes

I keep my GenAI interview prep as open notes: ML, deep learning, MLOps, LLMs, RAG, agents, evaluation, and system design. [gen-ai-interview-prep](https://github.com/siddhantjain603/gen-ai-interview-prep)

---

## Connect

<p align="left">
<a href="mailto:jainsiddhant603@gmail.com">
  <img src="https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white"/>
</a>
<a href="https://linkedin.com/in/siddhant-jain-ai">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?logo=linkedin&logoColor=white"/>
</a>
<a href="https://github.com/siddhantjain603">
  <img src="https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white"/>
</a>
<a href="https://ai-portfolio-two-coral.vercel.app">
  <img src="https://img.shields.io/badge/Portfolio-FF7A1F?logo=vercel&logoColor=white"/>
</a>
</p>
