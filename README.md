<div align="center">

[![AI you can inspect. Explore Navora.](assets/profile-hero.png)](https://github.com/Prokalo/Navora)

# Elias Arellano Campos

**Applied AI Engineer · Founder of Prokalo**

*I build AI systems that show their work.*

[Portfolio](https://eliasarellano.dev) · [LinkedIn](https://linkedin.com/in/eliasarellanocampos) · [Email](mailto:elias.arellano.campos@gmail.com)

</div>

I build AI systems for work people need to verify, from software agents that record their decisions to insurance reports that keep scoring deterministic. At Prokalo, I turn those ideas into tools for engineering and insurance teams.

| **0.9924 AUC** | **97.1% F1** | **0.39 → 0.58** |
|:---:|:---:|:---:|
| Seizure detection on pediatric EEG, ~0.23% positive class | Explainable fraud detection with SHAP | Precision of semantic search over 210K+ reviews (5 test queries) |

## Featured build

### Navora · an inspectable software factory in development

I'm building Navora to coordinate AI agents across a software engineering workflow. The current foundation includes typed agent handoffs, human approval gates, and an append-only event log for replaying runs.

[Explore Navora's architecture and current progress](https://github.com/Prokalo/Navora)

<details>

<summary>What can I inspect in Navora today?</summary>

- **Handoffs.** Typed records define what each agent receives and returns.
- **Approval.** The workflow records human decisions at approval gates.
- **Replay.** The event log lets you reconstruct the order of steps after a run.

The current workflow runs offline with mocked models and delivery. [Browse the workflow graphs](https://github.com/Prokalo/Navora/blob/main/docs/architecture/GRAPHS.md).

</details>

## Recent projects

- **[Quirón Shield Survey](https://github.com/E-techgod/ai-report-feedback)** turns 20 insurance assessment answers into three ranked priorities and a downloadable PDF. Rules calculate the score and rank the priorities. AI writes a short explanation, with template copy as a fallback.
- **[Quirón OS](https://github.com/Prokalo/quiron-os)** is the early foundation for an insurance operations platform. Its TypeScript workspace enforces boundaries between business modules and validates a shared event format.
- **[M5 Demand Forecasting](https://github.com/E-techgod/forecasting-m5)** benchmarks three demand forecasting baselines on Walmart's M5 dataset using a held-out 28-day window.
- **[Document Chunker](https://github.com/E-techgod/document-chunker)** reconstructs headings, lists, and tables from PDFs, then compares chunking strategies and validates their output before downstream retrieval.

<details>

<summary>How does the Shield Survey use AI?</summary>

1. The rules engine scores the answers and ranks the three priorities.
2. The model receives the computed results and drafts an executive summary and short explanations for each priority.
3. The app validates the text and uses a template if it cannot get a valid response. The web report and PDF use the same finalized content.

[Read the implementation notes](https://github.com/E-techgod/ai-report-feedback#report-ai-and-pdf).

</details>

## Machine learning work

- **[EEG Seizure Detection](https://github.com/ZAYNKD40/DataScience_Seizure_Project)** is a team project from a datathon with UH's HEP. The team compared CNN, CNN+LSTM, CNN+GRU, and TCN models on 23-channel pediatric EEG (CHB-MIT) using a patient-level split. With a ~0.23% positive class, it reached **F1 0.8537 and AUC 0.9924**, using weighted loss, threshold tuning, and gradient clipping, with saliency maps for per-patient error analysis.
- **[Explainable Fraud Detection](https://github.com/E-techgod/fraud-detection-ml)** pairs a Random Forest with SHAP to show which features drive each prediction. On a 108K-sample balanced holdout it reached **97.1% F1, 98.2% recall, 96.0% precision, and 0.999 ROC-AUC**, with 84 false positives against 2,016 frauds caught (99.55% accuracy).
- **[Amazon Review Semantic Search](https://github.com/E-techgod/amazon_search_engine)** improved average precision from **0.39 to 0.58** over a Boolean baseline across five test queries on 210,000+ reviews, with SBERT retrieval behind a Flask API.

More projects · [Tennis RAG coach](https://github.com/E-techgod/AI-Tennis) · [ATP match predictor](https://github.com/E-techgod/tennis-winner-predictor) · [F1 driver recognition](https://github.com/E-techgod/f1_driver_recognition) · [Mission Zero](https://github.com/E-techgod/mission-zero)

**Toolbox:** Python · PyTorch · TensorFlow · scikit-learn · SHAP · RAG and LLM APIs · Flask · Streamlit · TypeScript · Next.js · Supabase

## Background

**University of Houston** · B.S. in Computer Science, magna cum laude (May 2026). Concentration in Data Science & Machine Learning, minor in Mathematics.

Open to AI/ML engineering and data science roles in Austin or remote, and to collaborations on agent workflows, retrieval, and evaluation.

**U.S. work authorization** · Active OPT · TN visa eligible · No H-1B sponsorship required

<div align="center">

*Cleaner data and clearer reasoning beat bigger models.*

</div>
