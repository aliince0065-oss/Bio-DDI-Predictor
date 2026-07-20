# Bio-DDI Predictor

> A Hybrid Ensemble Learning and NCBI-Integrated, Semantically Augmented Framework for Drug-Drug Interaction Discovery

[![Status](https://img.shields.io/badge/Status-In_Development-yellow.svg)](https://github.com/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![MATLAB](https://img.shields.io/badge/MATLAB-R2026a%2B-orange.svg)](https://www.mathworks.com/)
[![Python](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](https://www.python.org/)

---

## ⚠️ Project Status

**Under active development — prototype / architecture-validation phase.**

Core pipeline components (molecular ingestion, ensemble classification, RAG-constrained literature synthesis) are being implemented and tested individually. The graphical interface (`BioDDIGUI.mlapp`) and prospective validation against held-out compound pairs have not yet been completed. See [Roadmap](#️-roadmap) for current status.

---

## 📌 Overview

Drug-drug interaction (DDI) prediction is a persistent bottleneck in pharmaceutical R&D. Existing computational approaches often rely on proprietary datasets, coarse molecular descriptors, opaque probability outputs, or unconstrained generative AI components prone to factual confabulation.

**Bio-DDI Predictor** addresses this by enforcing a strict architectural separation between two stages:

- **A deterministic classification layer:** An ensemble of calibrated machine learning models decides *whether* an interaction is likely.
- **A literature-constrained interpretation layer:** A retrieval-augmented LLM explains *why*, using only text retrieved from verified PubMed abstracts.

> The language model never makes the interaction call itself; it only synthesizes an explanation from evidence the pipeline has already retrieved. This significantly mitigates the risk of the LLM inventing a mechanism that isn't supported by literature.

---

## 🏗️ Architecture

```text
 Compound A, Compound B
          │
          ▼
 ┌─────────────────────────┐
 │ PubChem REST API        │  → canonical SMILES
 └─────────────────────────┘
          │
          ▼
 ┌─────────────────────────┐
 │ RDKit (persistent Python│  → 2D topological fingerprints
 │ subprocess via pyenv)   │
 └─────────────────────────┘
          │
          ▼
 ┌─────────────────────────┐
 │ SVM (RBF) + Random      │  → consensus interaction
 │ Forest ensemble         │     probability
 └─────────────────────────┘
          │
          ▼
   Youden's J threshold
   (AUC-ROC calibrated)
          │
   probability exceeds threshold?
          │
         Yes
          ▼
 ┌─────────────────────────┐
 │ NCBI PubMed E-utilities │  → retrieved abstracts
 │ (CYP pathway query)     │     (cached locally)
 └─────────────────────────┘
          │
          ▼
 ┌─────────────────────────┐
 │ LLM (Claude 3.5 Sonnet  │  → mechanistic report,
 │ API / local Llama 3     │     strictly grounded in
 │ via Ollama)             │     retrieved literature
 └─────────────────────────┘
```

**Ingestion & feature engineering** — PubChem REST API resolves canonical SMILES; a persistent Python/RDKit subprocess (managed via MATLAB's `pyenv`) converts these into high-dimensional 2D substructure fingerprints, with `containers.Map`-based caching to avoid redundant computation across a compound library.

**Harmonized classification** — Trained on the Stanford BioSNAP Decagon polypharmacy network and the SIDER side-effect database, mapped to a common PubChem CID / InChIKey space. An RBF-kernel SVM and a Random Forest classifier are combined into a consensus probability. Class imbalance is handled with Tomek Links undersampling and cost-sensitive class-weighting rather than SMOTE, to avoid synthesizing biochemically implausible training examples.

**Analytic thresholding** — The classification cutoff is not chosen empirically; it is derived from Youden's J statistic on the AUC-ROC curve, maximizing sensitivity + specificity jointly.

**Constrained RAG interpretation** — Only when the consensus probability exceeds the calibrated threshold does the pipeline query NCBI PubMed E-utilities for literature on the flagged compound pair and relevant CYP450 pathways. The LLM (Claude 3.5 Sonnet via API, or Llama 3 via local Ollama) is restricted to synthesizing a report from this retrieved context — it does not independently predict interactions.

---

## 🗺️ Roadmap

- [ ] **Data pipeline** — Unified CID/InChIKey harmonization across BioSNAP Decagon + SIDER
- [ ] **Core classification engine** — MATLAB ↔ RDKit IPC bridge, Tomek Links undersampling, SVM/Random Forest ensemble
- [ ] **Threshold calibration** — Youden's J / AUC-ROC implementation and validation
- [ ] **RAG module** — PubMed E-utilities fetcher + Claude 3.5 / Ollama API bridge
- [ ] **Graphical interface** — `BioDDIGUI.mlapp` via MATLAB App Designer
- [ ] **Validation** — Prospective testing against held-out compound pairs with known clinical interaction profiles

*(Checkboxes will be updated as each component reaches a working, tested state.)*

---

## 🛠️ Tech Stack

| Domain | Tool / Library |
| :--- | :--- |
| Primary platform | MATLAB (App Designer, `.mlapp`) |
| Cheminformatics engine | Python 3.11+, RDKit (via MATLAB `pyenv` IPC) |
| Data sources | PubChem REST API, Stanford BioSNAP Decagon, SIDER |
| Literature retrieval | NCBI PubMed E-utilities REST API |
| Semantic interpretation (RAG) | Claude 3.5 Sonnet API, or Llama 3 via local Ollama |

---

## 🚀 Getting Started

> Setup instructions will be finalized once the core pipeline stabilizes. Current expected requirements:

- MATLAB R20206a or later (with Python interface / `pyenv` support)
- Python 3.11+ with RDKit installed in the environment `pyenv` points to
- API credentials (if using cloud LLM inference) set as environment variables — **never committed to source control**:

  ```bash
  export ANTHROPIC_API_KEY="your-key-here"
  ```

- (Optional) [Ollama](https://ollama.com/) installed locally if running Llama 3 without cloud dependency

```matlab
% Example execution flow (subject to change as the interface stabilizes)
predictor = BioDDIPredictor();
result = predictor.evaluatePair("CompoundA", "CompoundB");
```

---

## ⚠️ Limitations

- Current fingerprinting uses 2D topological features only; 3D conformational or pharmacophore-based descriptors are a possible future extension.
- RAG output quality is bounded by PubMed abstract availability — compounds with sparse published literature yield thinner, less confident mechanistic reports.
- The Youden's J threshold optimizes sensitivity/specificity balance generally; specific clinical use cases may require asymmetric threshold tuning depending on the relative cost of false negatives vs. false positives.
- This tool is a research prototype and is **not validated for clinical decision-making**.

---

## 📝 Author's Note

This project is being developed independently by a second-year Bioengineering undergraduate student at Yıldız Technical University, Istanbul, under a zero-budget framework — institutional MATLAB academic licensing, open-access biomedical APIs, and locally hosted open-source LLM runtimes. No external funding, lab, or institutional supervision is involved.

---

## 📜 License

Distributed under the **GNU General Public License v3 (GPLv3)**. See [`LICENSE`](./LICENSE) for full terms.

---

## 📚 References

1. **Decagon Dataset (BioSNAP):** Zitnik, M., Agrawal, M., & Leskovec, J. (2018). Modeling polypharmacy side effects with graph neural networks. *Bioinformatics*, 34(13), i457-i466.
2. **SIDER Database:** Kuhn, M., Letunic, I., Jensen, L. J., & Bork, P. (2016). The SIDER database of side effects and drug indications. *Nucleic Acids Research*, 44(D1), D1075-D1079.
3. **RDKit Cheminformatics:** Landrum, G. (2016). RDKit: Open-source cheminformatics. *Online: http://www.rdkit.org*.
4. **PubChem REST API:** Kim, S., et al. (2023). PubChem 2023 update. *Nucleic Acids Research*, 51(D1), D1373-D1380.
5. **NCBI PubMed E-utilities:** Sayers, E. (2010). Entrez Programming Utilities Help. *National Center for Biotechnology Information (US)*.
6. **Youden's J Statistic:** Youden, W. J. (1950). Index for rating diagnostic tests. *Cancer*, 3(1), 32-35.
7. **Tomek Links Sampling:** Tomek, I. (1976). An experiment with the edited nearest-neighbor rule. *IEEE Transactions on Systems, Man, and Cybernetics*, (6), 448-452.
8. **Retrieval-Augmented Generation (RAG):** Lewis, P., et al. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. *Advances in Neural Information Processing Systems*, 33, 9459-9474.
