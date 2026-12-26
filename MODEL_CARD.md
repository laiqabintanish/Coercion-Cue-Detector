# Model Card: Coercion-Cue Detector

**Version:** 1.0 (Prototype)  
**Authors:** Laiqa Bint Anish, Leyshasri Gandhi, Shraddha R. Ajith  
**Last Updated:** December 2026  

> For setup, quickstart instructions, and the high-level evaluation chart (`ablation__results.jpeg`), see [`README.md`](README.md).

---

## 1. Model Details & Architecture
The `coercion-cue-detector` is an interpretable, CPU-friendly NLP pipeline designed to flag multi-turn social engineering escalation (`urgency`, `isolation`, `authority_bias`) while suppressing false alarms on urgent, legitimate messages (hard negatives).

* **Lexical Representation:** TF-IDF vectorization over message text to capture surface-level coercion keywords and phrasing.
* **Conversational Context Features:** Sliding-window aggregation over preceding turns within each `chat_id` to capture role shifts, story framing, and escalation trajectory.
* **Sliding-Window Pressure Meter:** Tracks cumulative coercion intensity across consecutive turns rather than scoring isolated messages independently.
* **Model Variants Evaluated:**
  1. `Lexical only` (single-message baseline, threshold `0.5`)
  2. `Context only` (story / roles / escalation signals, threshold `0.3`)
  3. `Combined` (sliding window + context + pressure meter, threshold `0.3`)

---

## 2. Intended Use & Out-of-Scope Boundaries
* **Intended Use:** High-school research prototype demonstrating multi-turn escalation modeling, hard-negative evaluation, and reproducible NLP auditing workflows for academic portfolios (e.g., NUS/NTU admissions).
* **Out-of-Scope / Not Suitable For:**
  * Production deployment in live messaging platforms, banking/fraud engines, or safety-critical moderation without extensive real-world validation.
  * Automated punitive actions (e.g., account bans or law-enforcement flagging) based on model scores alone.
  * Generalization to unseen languages, heavily obfuscated slang, voice/image scams, or long multi-day grooming conversations outside the dataset schema.

---

## 3. Dataset & Label Reconciliation Audit
* **Dataset File:** `coercion_cue_dataset_clean-v3-fixed.csv`
* **Scale & Splits:** 180 curated/synthetic message rows across 131 unique `chat_id`s, grouped cleanly to prevent leakage across splits:
  * **Train:** 126 rows
  * **Dev:** 28 rows (used for threshold tuning)
  * **Test:** 26 rows (held-out final ablation)
* **Label Audit (`hn_` Prefix Fix):** During manual review prior to final evaluation, 3 mislabeled hard-negative rows (including `hn_14` and `hn_15`) were identified and reconciled. Post-audit verification confirmed **0 label mismatches** across all 180 rows.

---

## 4. Threshold Selection & Trade-Offs
* Lowering the decision threshold from **`0.5`** (Lexical baseline) to **`0.3`** (Context and Combined variants) on the dev split prioritized **Scam Recall** while relying on conversational context features to prevent a spike in **Hard-Negative False Positive Rate (FPR)**.
* On the held-out 26-message test split, the **Combined** and **Context only** variants achieved **100.0% Scam Recall** and **0.00% Hard-Negative FPR** (see chart and summary table in [`README.md`](README.md)).

---

## 5. Limitations & Failure Modes
* **Small Evaluation Sample:** The held-out test split contains only **26 messages**. A `100.0%` recall / `0.00%` FPR score reflects performance on this narrow benchmark and should **not** be interpreted as zero-error real-world performance.
* **Synthetic / Curated Distribution:** Messages are cleaner and more structured than noisy, multi-lingual, or adversarial real-world chat logs (e.g., typos, code-switching, emoji obfuscation).
* **Dev Threshold Floor Sensitivity:** Thresholds tuned on a 28-row dev split may overfit to the current dataset's class balance and wording patterns.
* **Single-Domain Scope:** The `Combined` model does not outperform `Context only` on this small test split; a larger, noisier dataset is required to clearly separate their marginal gains.

---

## 6. Ethical Considerations & Methodology Transparency
* **AI-Assisted Development:** Colab boilerplate and scaffolding were drafted with AI assistance. Problem formulation, dataset curation, manual label auditing (`hn_` reconciliation), ablation design, and error analysis were executed and verified by the team.
* **Privacy:** Contains no real-world personal user data, phone numbers, or private chat transcripts.
* **License:** Released under the [MIT License](LICENSE).
