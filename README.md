# Coercion-Cue-Detector
Multi-turn social engineering coercion detector with sliding-window context and hard-negative false-alarm evaluation.
## Quickstart / How to Reproduce
1. Open `Coercion_cue_detector.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Upload `coercion_cue_dataset_clean-v3-fixed.csv` when prompted (or place it in the Colab working directory).
3. Select **Runtime → Run all** (runs end-to-end in under ~30 seconds on CPU).
4. Review the printed ablation table (`Lexical only`, `Context only`, `Combined + Pressure Meter`) and error-analysis summary.

*Environment:* Python 3.x with `pandas`, `numpy`, and `scikit-learn` (all pre-installed in Google Colab).

## Team & Methodology Transparency
- **Team Members:** Laiqa Bint Anish, Leyshasri Gandhi, and Shraddha R. Ajith — collaborative research prototype covering problem formulation, dataset curation, label auditing (reconciling 3 flipped `hn_` rows), ablation evaluation, and GitHub deployment.
- **Tooling Note:** Developed with AI-assisted coding for Colab scaffolding; dataset auditing, experimental design, and error analysis were conducted and verified by the team.

## License
This project is released under the [MIT License](LICENSE).
