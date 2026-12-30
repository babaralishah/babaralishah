# Babar Ali Shah

**AI/ML & Software Engineer | LLM Applications, RAG & Evaluation | Python**
**Fermoy, Co. Cork, Ireland — open to AI/ML and Software Engineer roles (LLM applications, RAG, evaluation) in Ireland, remote/hybrid Cork**

[Portfolio](https://babaralishah.github.io) · [LinkedIn](https://www.linkedin.com/in/babar-ali-shah-data-scientist/) · [ORCID](https://orcid.org/0009-0007-2002-3735) · [Zenodo](https://doi.org/10.5281/zenodo.21101145) · [Email](mailto:syedbabar957@gmail.com)

---

## About

I'm an AI/ML and software engineer based in Fermoy, Co. Cork, building LLM applications with a focus on retrieval-augmented generation (RAG), evaluation, and knowing when a system should abstain instead of guessing. I build RAG pipelines end to end — chunking, embedding, hybrid retrieval, reranking, generation, and evaluation — and have worked under contract via Turing on LLM evaluation, red-teaming, and SFT/RLHF data preparation and evaluation projects for AI labs and clients.

I'm open to AI/ML & Software Engineer roles in LLM applications, RAG, and evaluation in Ireland (remote/hybrid Cork). Research below is evidence of how I work: measured, reproducible, and honest about failure modes.

## Featured projects

### [rag-stack](https://github.com/babaralishah/rag-stack) — a fully local RAG system
Ollama · sentence-transformers · FAISS · FastAPI · Streamlit · Docker

A document question-answering system that runs entirely on local infrastructure, with no paid APIs. Ingests PDFs, chunks with overlapping windows, retrieves via a persistent FAISS index, and generates grounded answers with source citations (file, page, snippet). A similarity-threshold guardrail returns "I don't know" when retrieval confidence is too low, rather than forcing an answer.

→ [Live demo on Hugging Face Spaces](https://babaralishah-rag-llm-app.hf.space/)

### Modular RAG ablations — chunking, retrieval, reranking
Hybrid BM25 + dense retrieval · cross-encoder reranking

A self-directed ablation study varying chunking strategy, embedding model, retrieval architecture, and reranking, measuring their effect on answerability and retrieval quality.

## Publications

**["What Improves RAG? A Controlled Ablation Study of Retrieval Augmentation Strategies in Biomedical Question Answering"](https://doi.org/10.5281/zenodo.21101145)**
Shah, B.A. (2026). Zenodo preprint (not peer-reviewed). DOI: 10.5281/zenodo.21101145

A systematic ablation across five retrieval configurations and eight retrieval metrics.

## Experience

- **AI Research Engineer — Turing** (Mar 2024 – Dec 2025) and **Software Engineer — Turing** (Sep – Oct 2026), with a break between contracts. LLM evaluation, red-teaming, agentic tool-use benchmarking, multimodal bias evaluation, and SFT/RLHF data preparation and evaluation for AI lab/client programmes.
- **Software Development Engineer — Techfision** (Jun 2023 – Mar 2024). Built "Kaarka," an AI-powered real estate app with recommendation algorithms and user analytics.
- **Software Engineer — The Right Software** (May 2022 – May 2023). Backend/API development and performance optimisation.
- **Associate Software Engineer — MicroMerger** (Jul 2020 – Apr 2022). Airflow ETL pipelines migrating multi-GB MySQL data to ClickHouse.

## Education

B.Sc. Computer Science, International Islamic University, Islamabad (2016–2020).

## Skills

Python · LLM applications · RAG (FAISS, BM25, hybrid search, reranking, chunking) · LLM evaluation & red-teaming · SFT/RLHF data preparation and evaluation · RAGAS · FastAPI · Docker · SQL/PostgreSQL · AWS · GCP · Hugging Face Transformers · Ollama · Airflow
