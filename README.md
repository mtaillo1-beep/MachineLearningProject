# Predicting Industrial Machine Failure

1. Download the AI4I dataset from https://archive.ics.uci.edu/dataset/601/ai4i . Extract the official CSV (`ai4i2020.csv`) into this folder next to `main.py`.
2. Open a terminal in this folder. On Windows run `py -m pip install -r requirements.txt` (or use `python` instead of `py`).
3. Optional: `py main.py --eda-only` to produce exploratory figures without training.
4. Run `py main.py` to train and evaluate all models. This uses CPU only. A warning about undefined precision for the majority baseline is expected during cross-validation because it predicts no failures.
5. Return `results.zip` to ChatGPT for the report. It contains all metrics, figures and predictions. No need to send screenshots.
6. Create a public GitHub repository and upload main.py, requirements.txt, README.md, and optionally the results and final report. Send the public repository URL for the report. The dataset is CC BY 4.0; retain attribution if you redistribute it.

Dataset: Stephan Matzka, AI4I 2020 Predictive Maintenance Dataset, UCI Machine Learning Repository, 2020, https://doi.org/10.24432/C5HS5C.
