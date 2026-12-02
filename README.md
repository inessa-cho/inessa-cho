## Independent Research Engineering & Technological Self-Reliance

I build and evaluate retrieval and AI systems on infrastructure I run myself: a small CPU cluster of repurposed consumer machines, local-first tools, and pipelines designed to be measured, reproduced and kept within budget.

By self-reliance I mean something practical: with limited resources, an individual can still run serious research, check results independently, and make knowledge easier to reach.

[Research Portfolio](https://inessa-cho.github.io/research-portfolio/) · [LinkedIn](https://www.linkedin.com/in/inessa-cho-590776378/) · [Hugging Face](https://huggingface.co/inessa-cho)

---

### Focus

**Information Retrieval** · **Adaptive / Agentic IR** · **NLP / RAG**

Research engineering · Paper-to-code and reproducibility · Evaluation and optimization · AI-assisted software engineering and QA

---

### Selected work

**[K-Drug Atlas](https://github.com/inessa-cho/k-drug-atlas-research) — retrieval research on Korean public drug data**

Auditing, normalizing and evaluating government drug datasets for hybrid retrieval.
- Profiled 22 datasets (2,454 files, 1.25M records), with SHA-256 checks on every file before parsing; normalization, entity-resolution and chunking stages each have a verifier, and most have unit tests.
- LLM-judge evaluation of 1,060 query–document pairs: two judges from different model families plus an adjudicator, Cohen's κ 0.914, verbatim evidence-quote checks, and pass criteria fixed before the pilot.
- Cost guard with a hard cap: the main run cost $6.94 against a $9.16 plan.
- CPU embedding benchmark across PyTorch and ONNX Runtime: vectors identical to cosine ≥ 0.99999999996 across backends and nodes; INT8 rejected on a retrieval-quality gate.

**[Industrial Merchant](https://github.com/inessa-cho/industrial-merchant) — deterministic simulation engine**

A 60-day commodity-trading simulation in pure Python (standard library only).
- Bit-portable RNG, versioned atomic saves, and a news-driven economic model: 6 countries, 108 markets, 45 supply-chain links.
- 113 engine tests and 79 content-validation checks.

**[Industrial Merchant Balance Lab](https://github.com/inessa-cho/industrial-merchant-balance-lab) — Monte Carlo experiments**

Evidence for game-balance decisions, run against a pinned engine and agent library.
- 14 scripted trader agents ([Agent Lab](https://github.com/inessa-cho/industrial-merchant-agent-lab)), paired seeds, confidence intervals and Pareto comparison; resumable runs with content-addressed IDs.
- Two experiment rounds recorded, including 8 parameter studies at 100 games per agent and configuration.

**[ForkLab](https://github.com/inessa-cho/forklab) — reproducible local IR experiments**

A CLI for BM25, dense and hybrid retrieval runs (nDCG@10, Recall@100) with config and data snapshots, hashes and run records, plus AST-based analysis of public repositories.

**[Takoyaki Cooking RL](https://github.com/inessa-cho/takoyaki_cooking_rl) — reinforcement learning**

Tabular Q-learning against rule-based and random agents on a timed 4×4 grid. Raw-state Q-learning fails to serve a tray at 1,000 episodes; a compact state representation reaches the four-tray maximum. Frozen evaluation seeds and a result-verification script; one training seed.

**[BadAppleCats](https://github.com/inessa-cho/BadAppleCats) — embedding retrieval**

Video frames rebuilt as cat-image mosaics using CLIP embeddings, FAISS nearest-neighbour search and brightness matching.

---

### Research infrastructure

- **Three-node Ray cluster** on repurposed CPU-only machines, used where measurements justify it. Text chunking ran in 5.2 s with local processes and 79 s across the cluster because transfers dominated, so that stage stays local.
- **Storage manager** for research artifacts: SHA-256 manifests, verified collection with quarantine on mismatch, a run ledger, and selective backups.
- **Smartphone compute farm** with job queues, checkpoints and thermal controls for long simulation batches.

---

### How I work

- **Measure before deciding.** Plans state pass criteria in advance; reports separate measured values from estimates.
- **Make results reproducible.** Pinned dependencies, fixed seeds, frozen configurations and checksummed outputs.
- **Test the pipeline, not only the code.** Verifiers rebuild and compare outputs; tests cover failure paths such as key redaction and budget refusal.
- **Spend deliberately.** Paid API calls go through preflight cost checks and hard caps.
- **Stay local-first.** Prefer tools that run offline on modest hardware, and data that stays under my control.

---

### Background

Over three years in security consulting. I now work on research engineering for retrieval and AI systems, aiming at roles in research engineering, LLM evaluation, AI-assisted QA and AI agent development, with a long-term interest in graduate research in IR/NLP.

Python · SQL/PostgreSQL · SQLite · FastAPI · Ray · PyTorch · ONNX Runtime · FAISS · ChromaDB · Docker · Git

<sub>More public projects: [PaperMill](https://github.com/inessa-cho/papermill) · [Habr Kor](https://github.com/inessa-cho/habr_kor) · [Daily Monitoring Pipeline](https://github.com/inessa-cho/DailyMonitoringPipeline) · [Reddit RAG](https://github.com/inessa-cho/reddit-rag) · [Robust NLP Shift Lab](https://github.com/inessa-cho/robust-nlp-shift-lab)</sub>
