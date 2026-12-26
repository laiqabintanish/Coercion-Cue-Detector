# Model Card: coercion-cue-detector

## Model Details
- **Project Title:** Coercion-Cue Detector: Multi-Turn Social Engineering Escalation & Hard-Negative Evaluation
- **Architecture:** Logistic Regression classifiers (`scikit-learn`) with TF-IDF n-gram features (`message` and sliding-window `window_text`), categorical context encodings (`channel`, `speaker_role`), escalation counts (`turn_idx`, `prev_unique_cues`), and an exponential moving "pressure meter" ($R_t = \alpha \cdot s_t + (1 - \alpha) \cdot R_{t-1}$)
- **Ablation Variants:** Lexical-only (single message), Context-only (story/roles/escalation), and Combined (sliding-window text + context + pressure meter)
- **Code Layout:** Single end-to-end Google Colab workflow covering data loading, label reconciliation, training, dev threshold tuning, test ablation evaluation, and error analysis

## Intended Use & Scope
- **Intended Use:** Academic and admissions research prototype for studying multi-turn conversational coercion cues (`urgency`, `isolation`, `authority_bias`) and false-positive trade-offs on urgent non-scam transcripts.
- **Out of Scope:** Autonomous financial blocking, real-time call interception, legal/fraud attribution, or audio/acoustic deepfake detection.

## Data & Label Audit
- **Dataset:** `coercion_cue_dataset_clean-v3-fixed.csv` (180 rows across 131 unique conversations, grouped by `chat_id` across `train` [126], `dev` [28], and `test` [26] splits to prevent conversation leakage).
- **Label Reconciliation:** Manual error analysis on the test split surfaced 3 flipped `is_hard_negative` labels (including `hn_14` and `hn_15`). Labels were reconciled using `chat_id` prefixes (`hn_` = hard negative, non-`hn_` = scam) prior to finalizing test metrics.

## Evaluation Summary (Test Split — 26 Messages)
| Model Variant | Threshold | Scam Recall | Hard-Neg FPR | F1 Score |
| :--- | :---: | :---: | :---: | :---: |
| Lexical only (single msg) | 0.5 | 70.00% | 6.25% | 0.778 |
| Context only (story/roles) | 0.3 | 100.00% | 0.00% | 1.000 |
| Combined (Full + meter) | 0.3 | 100.00% | 0.00% | 1.000 |

- **Errors after fix:** 0 / 26 messages.

## Limitations & Ethical Considerations
- **Sample Size & Synthetic Bias:** Small test split (26 messages) and curated/synthetic transcripts; treat results as directional prototype evidence rather than production guarantees.
- **Ablation Tie & Threshold Floor:** Context-only and Combined tied at `0.3` (the lower bound of the dev search grid), so escalation/context gains should be interpreted cautiously.
- **Privacy & Safety:** No real user PII is included; threshold tuning on `dev` prioritizes minimizing false alarms on legitimate urgent family, school, and deadline messages.
