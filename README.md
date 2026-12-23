# Elias Arellano Campos

**Applied AI Engineer · Founder of Prokalo**

*AI engineering, beyond the model.*

At Prokalo, I build AI systems for engineering and insurance teams that need to verify decisions, manage risk, and automate work without giving up control. My focus is reliable agent workflows, retrieval, and evaluation.

[Portfolio](https://eliasarellano.dev) · [LinkedIn](https://linkedin.com/in/eliasarellanocampos) · [Email](mailto:elias.arellano.campos@gmail.com)

Open to full-time AI/ML engineering and data science roles in Austin or remote.

| **0.9924 AUC** | **97.1% F1** | **0.39 → 0.58** |
|:---:|:---:|:---:|
| Seizure detection on pediatric EEG, ~0.23% positive class | Fraud detection on a rebalanced holdout, with SHAP | Precision of semantic search over 210K+ reviews (5 test queries) |

## Featured build

### Navora · Agentic Software Factory

I'm building Navora to coordinate AI agents across the software engineering lifecycle, with the goal of making automated engineering work reviewable, recoverable, and accountable to a human owner.

Navora is in development. The current workflow runs offline with mocked models, transport and delivery. Live providers and production delivery are not yet validated.

**Offline validation (Dec 17, 2026):** 2,982 tests passed · 96.15% line and branch coverage · Linux CI passed. Both reproducible offline demos and 17 gate scenarios passed. [Validation report, including known limitations](https://github.com/Prokalo/Navora/blob/main/docs/architecture/SPEC-002.10-CLOSEOUT.md).

[![Intelligence, orchestrated. Explore Navora.](assets/navora-banner.svg)](https://github.com/Prokalo/Navora)

[Explore Navora's architecture and current progress](https://github.com/Prokalo/Navora)

<details>

<summary>What can I inspect in Navora today?</summary>

- **Handoffs.** Typed records define what each agent receives and returns.
- **Approval.** The workflow records human decisions at approval gates.
- **Replay and recovery.** An append-only event ledger and durable checkpoints restore execution state after interruptions; uncertain effects pause rather than being blindly retried.
- **Evaluation.** Offline trajectory and regression tests check recorded behavior, with efficiency and cost metrics derived from the ledger.

Reproduce the graph demo locally (Python 3.14+ and `uv`):

```sh
uv run python -m navora.graph.demo
```

[Workflow graphs](https://github.com/Prokalo/Navora/blob/main/docs/architecture/GRAPHS.md) · [Recovery design](https://github.com/Prokalo/Navora/blob/main/docs/architecture/SPEC-002-LEDGER-RECOVERY.md) · [CI history](https://github.com/Prokalo/Navora/actions)

</details>

## Recent projects

- **Insurance Needs Assessment** is a Next.js app deployed to production on Vercel for a major Mexican insurance brokerage (confidential client). It automates the generation of a personalized web report and downloadable PDF from 20 answers, with three ranked priorities. Deterministic rules own the scoring; AI explains the results, with validated output and a template fallback.
- **[Quirón OS](https://github.com/Prokalo/quiron-os)** is the early foundation for an insurance operations platform. Its TypeScript workspace enforces boundaries between business modules and validates a shared event format.
- **[M5 Demand Forecasting](https://github.com/E-techgod/forecasting-m5)** benchmarks three demand forecasting baselines on Walmart's M5 dataset using a held-out 28-day window.
- **[Document Chunker](https://github.com/E-techgod/document-chunker)** reconstructs headings, lists, and tables from PDFs, then compares chunking strategies and validates their output before downstream retrieval.

<details>

<summary>How does the assessment app use AI?</summary>

1. The rules engine scores the answers and ranks the three priorities.
2. The model receives the computed results and drafts an executive summary and short explanations for each priority.
3. The app validates the text and uses a template if it cannot get a valid response. The web report and PDF use the same finalized content.

</details>

## Machine learning work

- **[EEG Seizure Detection](https://github.com/ZAYNKD40/DataScience_Seizure_Project)** is a team project from a datathon with UH's HEP. The team compared CNN, CNN+LSTM, CNN+GRU, and TCN models on 23-channel pediatric EEG (CHB-MIT), training on seizure-positive patients and scaling from 1 to 4 patients under compute limits, with recording-level splits within those patients. With a ~0.23% positive class, it reached **F1 0.8537 and AUC 0.9924**, using weighted loss, threshold tuning, and gradient clipping, with saliency maps for per-patient error analysis.
- **[Explainable Fraud Detection](https://github.com/E-techgod/fraud-detection-ml)** pairs a Random Forest with SHAP to explain predictions. On a 27,054-sample holdout from a rebalanced dataset (2,053 fraud cases), it reached **97.1% F1, 98.2% recall, 96.0% precision, and 0.999 ROC-AUC**. Precision may be lower at real-world fraud prevalence.
- **[Amazon Review Semantic Search](https://github.com/E-techgod/amazon_search_engine)** improved average precision from **0.39 to 0.58** over a Boolean baseline across five test queries on 210,000+ reviews, with SBERT retrieval behind a Flask API.

More projects · [Tennis RAG coach](https://github.com/E-techgod/AI-Tennis) · [ATP match predictor](https://github.com/E-techgod/tennis-winner-predictor) · [F1 driver recognition](https://github.com/E-techgod/f1_driver_recognition)

**Toolbox:** Python · PyTorch · TensorFlow · scikit-learn · SHAP · RAG and LLM APIs · Flask · Streamlit · TypeScript · Next.js · Supabase

## Background

**University of Houston** · B.S. in Computer Science, magna cum laude (May 2026). Concentration in Data Science & Machine Learning, minor in Mathematics.

Open to collaborations on agent workflows, retrieval, and evaluation.

**U.S. work authorization** · Active OPT · TN visa eligible · No H-1B sponsorship required

<div align="center">

*Cleaner data and clearer reasoning beat bigger models.*

</div>
