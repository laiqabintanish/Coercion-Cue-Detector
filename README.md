# Coercion-Cue-Detector

**Multi-Turn Social Engineering Escalation & Hard-Negative Evaluation**

A reproducible NLP research prototype that detects multi-turn conversational coercion cues (`urgency`, `isolation`, `authority_bias`) while minimizing false alarms on urgent, legitimate non-scam messages (hard negatives such as family, school, and deadline texts).

---

## Repository Contents
| File | Description |
| :--- | :--- |
| `Coercion_cue_detector.ipynb` | Single end-to-end Google Colab notebook (data loading, label audit, training, dev threshold tuning, test ablation, error analysis). |
| `coercion_cue_dataset_clean-v3-fixed.csv` | Label-audited dataset (180 rows, 131 unique `chat_id`s) grouped across `train` (126), `dev` (28), and `test` (26) splits. |
| `MODEL_CARD.md` | Full technical specification: architecture, sliding-window pressure meter, label reconciliation audit, limitations, and scope. |
| `ablation__results.jpeg` | Visualization comparing Scam Recall, F1 Score, and Hard-Negative FPR across model variants on the test split. |
| `LICENSE` | MIT License. |

---

## Evaluation Results (Held-Out Test Split — 26 Messages)

| Model Variant | Threshold | Scam Recall | Hard-Neg FPR ↓ | F1 Score |
| :--- | :---: | :---: | :---: | :---: |
| **Lexical only** (single message) | 0.5 | 70.00% | 6.25% | 0.778 |
| **Context only** (story / roles / escalation) | 0.3 | 100.00% | 0.00% | 1.000 |
| **Combined** (sliding window + context + pressure meter) | 0.3 | 100.00% | 0.00% | 1.000 |

![Ablation Results on Held-Out Test Split](ablation__results.jpeg)

* **Key Takeaway:** Moving beyond single-message keywords to conversational context and escalation signals eliminated false positives on urgent non-scam messages and achieved 0 / 26 errors after label reconciliation.
* For architecture math, label-audit details (`hn_14` / `hn_15` fix), and prototype limitations (small synthetic test split and dev threshold floor), see **[`MODEL_CARD.md`](MODEL_CARD.md)**.

---

## Quickstart / How to Reproduce
1. Open `Coercion_cue_detector.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Upload `coercion_cue_dataset_clean-v3-fixed.csv` when prompted (or place it in the Colab working directory).
3. Select **Runtime → Run all** (runs end-to-end in under ~30 seconds on CPU).
4. Review the printed ablation table (`Lexical only`, `Context only`, `Combined + Pressure Meter`) and error-analysis summary.

*Environment:* Python 3.x with `pandas`, `numpy`, and `scikit-learn` (all pre-installed in Google Colab).

---

## Team & Methodology Transparency
* **Team Members:** Laiqa Bint Anish, Leyshasri Gandhi, and Shraddha R. Ajith — collaborative research prototype covering problem formulation, dataset curation, label auditing (reconciling 3 flipped `hn_` rows), ablation evaluation, and GitHub deployment.
* **Tooling Note:** Developed with AI-assisted coding for Colab scaffolding; dataset auditing, experimental design, and error analysis were conducted and verified by the team.

---

## License
This project is released under the [MIT License](LICENSE).
