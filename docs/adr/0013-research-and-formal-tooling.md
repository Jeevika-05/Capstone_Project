# ADR-0013: Research and formal-methods tooling — Python 3.14, TLA+ on Java 21

* **Status:** Proposed
* **Date:** 2026-11-27
* **Deciders:** Data Science lead (research), Theoretical CS lead (formal)

## Context

Research artefacts:

* a privacy-notice NLP study;
* a revocation-propagation simulation;
* benchmarks;
* a formal model of the consent lifecycle.

Available: Python 3.14.7 and Java 21. We were asked to document any Python-version gaps instead of silently downgrading.

**Wheel check on 2026-11-27** (`pip download --only-binary=:all: --python-version 3.14 --platform win_amd64`): numpy, pandas, scipy, scikit-learn, matplotlib, spaCy, torch, transformers, sentence-transformers, SimPy and JupyterLab **all have cp314 or pure wheels**. **No downgrade is needed.**

## Decision

**Python research (`research/`)**

* A project-local virtual environment (`python -m venv research/.venv`) — no global packages.
* Pinned `requirements.txt` (core: numpy, pandas, scikit-learn, spaCy + `en_core_web_sm`, SimPy, matplotlib, jupyterlab, `rfc8785`, `pynacl`, `cryptography`, pytest). A separate optional `requirements-transformers.txt` holds torch / sentence-transformers, which is a large download.
* **NLP study design:**
  * baseline: TF-IDF + logistic regression / linear SVM, classifying notice segments into DPDP notice elements (purpose, data categories, retention, withdrawal mechanism, grievance/Board complaint, CM mention);
  * optional: sentence-embedding classifier;
  * regex + spaCy rule extraction of retention periods and data categories;
  * evaluation: stratified k-fold precision, recall and F1, with fixed seeds.
* **Data:** our own **synthetic and hand-annotated** notices, plus, *subject to licence check*, a public research corpus such as OPP-115. We will not redistribute any corpus whose licence forbids it; a download script plus a citation is used instead. No real personal data.
* **Simulation:** SimPy discrete-event model of revocation propagation (Δ, S, s, number of fiduciaries, revocation rate, network failures). Outputs: enforcement-latency distributions and bandwidth, validated against measured M8 benchmarks.
* Reproducibility: a `make`-free `python -m research.run_all` entry point, fixed seeds, results written to `research/results/`, and executed notebooks committed with their outputs.

**Formal methods (`formal/`)**

* **TLA+** model `ConsentLifecycle.tla`, checked with **TLC** from `tla2tools.jar` (official GitHub release; downloaded by `formal/scripts/get-tla.ps1` with a pinned SHA-256 into `formal/tools/`, which is git-ignored — no global install). It runs on Java 21.
* Invariants and properties:
  * `NoProcessingWithoutActiveConsent`;
  * `BoundedEnforcement` (spec §11);
  * `RevokedSetMonotonic`;
  * `SdkEpochMonotonic`;
  * `FailClosedWhenStale`;
  * liveness `WithdrawalEventuallyEnforced`, under fairness.
* Optional: a symbolic protocol model in **ProVerif** (Windows binaries exist) or **Tamarin** (needs WSL). **We will ask the user before installing either.**

## Alternatives considered

| Option | Verdict |
|--------|---------|
| Downgrade to Python 3.12 for ML | Not needed: wheels exist for 3.14 |
| Conda | Not installed; venv is sufficient |
| Alloy instead of TLA+ | Good for structure, weaker for temporal/timing properties |
| Coq/Isabelle proofs | Too costly for the capstone timeline |

## Consequences

* torch is large, around 200 MB or more, so it is optional. The baseline study runs with scikit-learn only.
* TLC state spaces must be kept small: bounded time, 2 fiduciaries, 2 consents.
