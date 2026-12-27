# Hold Short • The case of the perfect desk

The model was recognizing the very observations it had trained on. A chronological replay catches 59.71% of delayed airport-hours, with 26.27% of all validation hours flagged. The original notebook and the replacement run together with saved outputs. See [the audit](AUDIT.md) for the strongest counterexample.

![Forward replay and monthly dispatch share](audit.png)

## Reproduce
1. Download roster.csv, messages.csv and outcomes.csv from the [official folder](https://drive.google.com/drive/folders/1pv1jpBLictXl0_69LoJtlNHYg-Xe93kr?usp=sharing). Place them next to notebook.ipynb. Signoff.ipynb is already incorporated. No other data is used.
2. Use Python 3.14 in a clean environment. Run the commands below.

       python -m pip install pandas==3.0.3 numpy==2.4.6 scikit-learn==1.9.0 matplotlib==3.11.0 threadpoolctl==3.5.0 jupyterlab
       jupyter lab notebook.ipynb

3. Restart the kernel and run all cells. The opening cells reproduce the flawed claim intentionally. Section 06 restarts from raw data. Run through section 10 to regenerate validation.csv (includes delayed), predictions.csv (no labels), audit.png and policy.json. Use case_id for joins. Risk is the tree ensemble score. The binary alert reflects actual dispatch capacity.

Training and validation use January–October only. November and December labels are unavailable. No test accuracy is claimed.
