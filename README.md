# ML Coursework — Uhunoma Osemwengie

This repository contains the Jupyter notebook for the machine learning coursework: `Uhunoma_Osemwengie_ML_CW.ipynb`.

Summary
- Goal: train and evaluate a multiclass classifier to identify songs from short humming/whistling audio.
- Notebook tested in Google Colab (uses `drive.mount`) and can be run locally with the required dependencies.

Quick start

1. Open the folder and launch Jupyter or upload the notebook to Colab:

   - Local: run `jupyter notebook` and open `Uhunoma_Osemwengie_ML_CW.ipynb`.
   - Colab: open the notebook in Colab, mount Google Drive when prompted and run cells.

Dependencies
- Python 3.8+
- Primary packages: `numpy`, `pandas`, `scikit-learn`, `librosa`, `matplotlib`, `seaborn`, `tqdm`, `joblib`, `IPython`

Install with pip:

```bash
pip install numpy pandas scikit-learn librosa matplotlib seaborn tqdm joblib ipython
```

Data
- The notebook downloads a sample dataset from GitHub (see the cell that sets `url`). By default it uses a Colab/Drive path (`/content/drive/...`).
- To run locally, either download the sample zip and update the paths in the notebook, or create a `data/` folder and place the `.wav` files there and update paths accordingly.

How the notebook is organized
- Data download & extraction (Google Drive friendly)
- Feature extraction (chroma, spectral centroid, tempo, RMS)
- Feature scaling, train/test split
- GridSearchCV hyperparameter tuning for an SVM
- Evaluation: confusion matrix and accuracy

Reproducibility
- Set random seeds in the notebook (GridSearchCV takes `cv` for cross-validation).
- Save trained models with `joblib.dump()` if you want to preserve results.

Notes & suggestions
- The notebook was developed for Colab; to run locally, remove or adapt `drive.mount` cells and the `/content/drive` paths.
- Consider adding a `requirements.txt` (use `pip freeze > requirements.txt` in your environment) and a small `data/` README or data-download script for GitHub readers.
