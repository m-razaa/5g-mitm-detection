# 5G MITM Detection — ML Pipeline

Machine learning pipeline for detecting MITM attack chain in a 5G core network, at the flow level. Benchmarks five classifiers (Random Forest, XGBoost, LightGBM, Logistic Regression, HistGradientBoosting) on both a binary (Benign vs. Attack) and a multi-class (Benign / Silent MITM / Session Takeover) formulation, with ANOVA-based feature selection and stratified 5-fold cross-validation as a stability check.

## Dataset

The dataset is publicly available on Zenodo: **[10.5281/zenodo.24750490](https://doi.org/10.5281/zenodo.24750490)**

Download the ML-ready CSV (`5g_mitm_dataset_ml_ready.csv`) and update `DATA_PATH` in the notebook to point to wherever you've placed it.
## Requirements

```
pip install -r requirements.txt
```

See `requirements.txt` for exact package versions used to generate the results below. 

## License

MIT — see `LICENSE`.
