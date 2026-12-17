# CrewAI Deep Research Agent

**A multi-agent system that turns a stack of research papers into an evidence-grounded literature review, a novel research proposal, and a peer-review style critique, with an evaluator-driven revision loop.**

Built with [CrewAI](https://www.crewai.com/), FAISS retrieval and OpenAI GPT-4o as part of the UChicago MS in Applied Data Science Capstone (Quarter 3).

---

## Table of Contents
1. [Overview](#overview)
2. [Key Features](#key-features)
3. [Architecture](#architecture)
4. [Repository Structure](#repository-structure)
5. [Data](#data)
6. [Setup](#setup)
7. [Usage](#usage)
8. [Results and Sample Outputs](#results-and-sample-outputs)
9. [Tech Stack](#tech-stack)
10. [Limitations and Future Work](#limitations-and-future-work)
11. [Acknowledgements](#acknowledgements)

---

## Overview

Writing a research proposal requires three distinct skills: surveying the literature, spotting a real gap and designing a study to fill it, and critically reviewing the result. This project assigns each skill to a dedicated LLM agent and lets them collaborate over a shared knowledge base of papers on **Generative AI in healthcare** (with a focus on LLM agents and Text-to-SQL over Electronic Health Records).

The pipeline:
1. **Ingests** research PDFs, chunks them and indexes them in a FAISS vector store.
2. Runs a **Deep Research Analyst** agent that performs 10+ targeted searches and produces a structured research report with a ranked research-gap registry.
3. Runs a **Research Proposal Architect** agent that drafts an 8-section proposal grounded in that report, validating its claims against the literature.
4. Runs a **Critical Research Evaluator** agent that fact-checks claims, scores the proposal on 7 dimensions (1-10 each, 70 total) and returns `VERDICT: PASS` or `VERDICT: FAIL` with revision instructions.
5. **Iterates**: if the evaluator fails the proposal, its feedback is injected into the proposal task and the crew runs again (up to `max_rounds`).

## Key Features

- **Three specialised agents** with distinct roles, goals, backstories and tool sets.
- **Six custom retrieval tools** exposed to the agents via `@tool`:
  `Search Knowledge Base`, `Search Research Gaps` (fans out over limitation / future-work / challenge queries), `Search Methodology`, `Search Findings and Results`, `Validate Claim Against Literature`, and `Search All Sources`.
- **Evidence grounding**: every agent must cite retrieved chunks; the evaluator uses `validate_claim` to check each major claim.
- **Structured proposal template**: Abstract, Background and Literature Review, Problem Statement and Research Questions, Proposed Gen AI Approach, Expected Impact, Limitations and Ethics (HIPAA, bias, human-in-the-loop), References, and an AI-use reflection.
- **Rubric-based evaluation**: problem motivation, gap validity, novelty, methodology soundness, feasibility, expected impact and literature grounding; pass threshold is >= 7/10 on every dimension.
- **Per-round artefacts**: research report, proposal and evaluation are saved as Markdown for every round.

## Architecture

```mermaid
flowchart TD
    A[Research PDFs<br/>papers/] -->|PyMuPDF text extraction| B[RecursiveCharacterTextSplitter<br/>chunk 400 / overlap 75]
    B -->|all-MiniLM-L6-v2 embeddings| C[(FAISS vector store)]
    C --> T[Custom CrewAI tools<br/>search / gaps / methodology /<br/>findings / validate_claim / list_sources]

    subgraph Crew [CrewAI sequential process - GPT-4o]
        R[Deep Research Analyst<br/>research_task] --> P[Research Proposal Architect<br/>proposal_task]
        P --> E[Critical Research Evaluator<br/>evaluation_task]
    end

    T -.-> R
    T -.-> P
    T -.-> E

    E -->|VERDICT: PASS| O[research_result_N.md<br/>proposal_result_N.md<br/>evaluation_result_N.md]
    E -->|VERDICT: FAIL + feedback| P2[Inject feedback into proposal_task]
    P2 -->|next round, up to max_rounds| R
```

| Agent | Task output | Tools |
|---|---|---|
| Deep Research Analyst | Papers reviewed, problem landscape, methodology survey, key findings, research-gap registry, recommended focus gap | search_knowledge_base, search_research_gaps, search_methodology, search_findings, list_all_sources |
| Research Proposal Architect | 8-section research proposal (context: research report) | search_knowledge_base, search_methodology, search_findings, validate_claim |
| Critical Research Evaluator | Claim verification, gap and novelty assessment, 7 dimension scores, verdict (context: report + proposal) | search_knowledge_base, validate_claim, search_research_gaps, search_findings |

## Repository Structure

```
crewai-deep-research-agent/
├── notebooks/
│   └── multi_agent_research.ipynb      # End-to-end pipeline: ingest -> index -> tools -> agents -> tasks -> iterative loop
├── outputs/                            # Real outputs from past runs (Markdown)
│   ├── run_01_ehr_text_to_sql_abstention/
│   ├── run_02_polaris_multi_agent_llm/
│   ├── run_03_polaris_scalability/
│   ├── run_04_ehr_text_to_sql/
│   ├── run_05_ehr_generative_ai/
│   └── early_prototype/                # First version of the loop (FINAL_PROPOSAL + per-round evaluations)
├── proposals/                          # Final proposals exported to Word
│   ├── proposal_ehr_text_to_sql_abstention.docx
│   ├── proposal_multi_agent_llm_scalability.docx
│   └── proposal_ehr_generative_ai.docx
├── papers/
│   └── README.md                       # Knowledge-base paper list (PDFs not redistributed)
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

Each `outputs/run_*` folder contains `research_result_<round>.md`, `proposal_result_<round>.md` and `evaluation_result_<round>.md`.

## Data

| Item | Details |
|---|---|
| Source | 18 published papers on LLMs / agents in healthcare and Text-to-SQL over EHRs (e.g. EHRSQL 2024 shared task overview, Polaris LLM Constellation, MedAide, CBR-SQL, Pneuma) |
| Format | PDF, grouped into `General Healthcare/` (10) and `Structured EHR/` (8) |
| Size | about 36 MB total |
| Processing | PyMuPDF text extraction -> 400-character chunks with 75-character overlap -> 384-d MiniLM embeddings -> FAISS index (`./faiss_db`, top-k = 3) |

The PDFs are third-party copyrighted works, so they are **not** included. See [`papers/README.md`](papers/README.md) for the exact file list and folder layout to recreate the knowledge base. The FAISS index is not committed either; the notebook rebuilds it in seconds.

## Setup

```bash
git clone https://github.com/DhanushRamachandran/crewai-deep-research-agent.git
cd crewai-deep-research-agent

python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env    # then add your OPENAI_API_KEY
```

Place the research PDFs under `papers/` as described in [`papers/README.md`](papers/README.md).

## Usage

1. Launch Jupyter from the repository root and open `notebooks/multi_agent_research.ipynb`.
2. In the **Load relevant documents** section, set `pdf_path` to the paper(s) you want the agents to work from.
3. Run all cells. The final cell calls:

```python
results = run_iterative_pipeline(max_rounds=3, output_dir="./output")
```

4. Per-round Markdown reports are written to `notebooks/output/` (git-ignored). Copy the runs you want to keep into `outputs/`.

To steer the pipeline to a different domain, edit the agents' `backstory` and the `research_task` / `proposal_task` descriptions.

## Results and Sample Outputs

All numbers below are copied from the evaluator agent's reports in `outputs/` (scores are out of 70; every run reached `VERDICT: PASS`).

| Run | Theme of generated proposal | Evaluator score |
|---|---|---|
| run_01 | Adaptive Abstention Framework for Enhancing Reliability in Clinical Text-to-SQL Systems | 58/70 |
| run_02 | Multi-agent LLM constellation for diverse clinical tasks (Polaris) | 57/70 |
| run_03 | Enhancing Scalability and Efficiency of Healthcare AI Systems: A Multi-Agent LLM Approach | 55/70 |
| run_04 | Generative AI for complex EHR data extraction (Text-to-SQL) | 59/70 |
| run_05 | Enhancing Healthcare with Robust Generative AI for EHRs | 59/70 |
| early_prototype | Schema-aware Text-to-SQL for EHRs | 57/70 (round 1), 54/70 (round 2) |

Good starting points:
- [`outputs/run_01_ehr_text_to_sql_abstention/proposal_result_3.md`](outputs/run_01_ehr_text_to_sql_abstention/proposal_result_3.md): full proposal
- [`outputs/run_01_ehr_text_to_sql_abstention/evaluation_result_3.md`](outputs/run_01_ehr_text_to_sql_abstention/evaluation_result_3.md): claim-by-claim review with dimension scores
- [`proposals/`](proposals/): Word versions of the final proposals

## Tech Stack

| Layer | Tools |
|---|---|
| Agent orchestration | CrewAI (`Agent`, `Task`, `Crew`, `Process.sequential`, `@tool`) |
| LLM | OpenAI GPT-4o via CrewAI `LLM` |
| Retrieval | LangChain, FAISS, Hugging Face `sentence-transformers/all-MiniLM-L6-v2` |
| Document processing | PyMuPDF, LangChain `RecursiveCharacterTextSplitter` |
| Environment | Python 3.13, Jupyter, python-dotenv |

## Limitations and Future Work

- **Single-paper ingestion by default**: the notebook indexes one PDF per run; a folder-level loader would let agents compare across the whole corpus.
- **Self-evaluation bias**: the evaluator uses the same LLM as the writer, so scores cluster in the mid-to-high 50s. A different model or a human rubric would make the verdict more meaningful.
- **Retrieval depth**: top-3 FAISS similarity search over small chunks; re-ranking or hybrid BM25 + dense retrieval could improve evidence quality.
- **Cost and latency**: each round issues many tool calls (`max_iter=10` per agent); caching retrieval results would reduce spend.
- **Future work**: export proposals to `.docx` automatically, add citation-format validation, and expose the pipeline as a CLI or Streamlit app.

## Acknowledgements

Developed for the **Research Capstone (ADSP 34002)** in the University of Chicago **MS in Applied Data Science** program. The knowledge-base papers belong to their respective authors and publishers.

**Author:** Dhanush Ramachandran ([@DhanushRamachandran](https://github.com/DhanushRamachandran))
