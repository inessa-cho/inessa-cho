# Inessa Cho

I build Python tools for information retrieval, NLP, and reproducible research: data pipelines, retrieval experiments, evaluation tooling, and practical automation.

My focus is **research engineering and technological self-reliance**: using accessible computing resources to expand what an individual can investigate, understand, and solve. This means independent research infrastructure, local-first tools, and better access to knowledge.

[Research Portfolio](https://inessa-cho.github.io/research-portfolio/) · [LinkedIn](https://www.linkedin.com/in/inessa-cho-590776378/) · [Hugging Face](https://huggingface.co/inessa-cho)

## Selected public projects

| Project | Implemented work | Evidence and limits |
| --- | --- | --- |
| [Takoyaki Cooking RL](https://github.com/inessa-cho/takoyaki_cooking_rl) | Timed cooking simulation comparing rule-based agents with tabular Q-learning | Experiment records, evaluation outputs, and a result verification script; single training seed |
| [Robust NLP Shift Lab](https://github.com/inessa-cho/robust-nlp-shift-lab) | AG News anomaly-detection baseline with TF-IDF and Isolation Forest | Scripts and recorded outputs; exploratory baseline, with embedding comparisons still planned |
| [Reddit RAG](https://github.com/inessa-cho/reddit-rag) | Local semantic retrieval pipeline using ChromaDB | Experimental retrieval code; not a validated end-to-end RAG benchmark |
| [Daily Monitoring Pipeline](https://github.com/inessa-cho/DailyMonitoringPipeline) | Python/PostgreSQL collection, clustering, summarization, and digest workflow | Implementation and operational documentation; current runtime not revalidated |
| [PaperMill](https://github.com/inessa-cho/papermill) | FastAPI/React writing application with resumable LLM generation, SQLite storage, token-budget preflight, and export | Application code and smoke tests; paid model calls require separate validation |
| [Habr Kor](https://github.com/inessa-cho/habr_kor) | Russian-to-Korean article translation with MADLAD and GPT post-editing | Personal application for cross-language knowledge access; no claimed translation benchmark |

Also: [BadAppleCats](https://github.com/inessa-cho/BadAppleCats), a CLIP/FAISS video-mosaic retrieval experiment. It remains a code snapshot with full reproduction unverified.

## Current research and engineering

The work below is currently private or local. These are implementation summaries, not public releases; source and data publication require separate review.

- **K-Drug Atlas — data quality and retrieval evaluation.** Korean public drug-data auditing, normalization, entity linking, and text chunking, alongside embedding/backend experiments and LLM-assisted relevance judgments. The evaluation tooling records prompts and configurations, checks evidence quotations, analyzes judge agreement, and enforces budget limits. Relevance labels remain draft pending review; this is research tooling, not a clinical system or a completed RAG product.
- **ForkLab — reproducible local IR experiments.** A Python CLI for static repository analysis and BM25/dense/hybrid retrieval comparisons, with configuration and data snapshots, hashes, run records, nDCG@10, and Recall@100. Its bundled synthetic fixture checks functionality; it does not establish real-world retrieval quality.
- **Industrial Merchant and its experiment labs — agents and optimization.** A deterministic trading simulation, scripted trader agents, and a Monte Carlo balance framework with pinned dependencies, paired seeds, resumable runs, and recorded results. These are simulation agents, not LLM agents.
- **Research infrastructure — distributed and resource-efficient computing.** A three-node Ray research environment, a lightweight storage manager with SHA-256 verification and resumable transfers, and a smartphone compute farm with job queues, checkpoints, and thermal controls. In a text-preprocessing comparison, local multiprocessing outperformed distributed execution because of transfer overhead; measured workload behavior guides the choice of execution mode.
- **Practical automation.** Task-progress reporting through GitHub Actions and Telegram, plus local tools for monitoring research jobs. A Blender Python toolkit for procedural 360° environments is another ongoing engineering project.

## Research direction

My interests center on **Information Retrieval**, **Adaptive / Agentic IR**, and **NLP / RAG**, supported by paper-to-code work, reproducibility, evaluation, and optimization. Adaptive retrieval and agentic research workflows are directions I am pursuing, rather than completed research claims.

I use AI-assisted development with an emphasis on reviewing code, testing failure cases, and distinguishing implementation checks from empirical evaluation. I am developing this portfolio toward **research engineering, AI-assisted QA, LLM evaluation, AI agent tooling, and workflow automation**.

## Background and tools

My background includes over three years in security consulting. I am building toward Python backend development, data engineering, and research engineering, with a long-term interest in graduate research in IR/NLP.

Tools used across projects include Python, SQL/PostgreSQL, SQLite, FastAPI, Docker, Git, Ray, scikit-learn, ChromaDB, FAISS, and Blender Python. Individual project READMEs document setup, scope, and limitations.
