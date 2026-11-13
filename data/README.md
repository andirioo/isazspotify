# Data Directory

This folder holds the dataset files. Large `.csv` files are ignored by git so they don't bloat your repository.

### How to get the dataset:
1. Download `dataset.csv` from Kaggle:
   - URL: [Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset)
2. Place the unzipped file as:
   - `data/raw/dataset.csv`

### Structure:
- `data/raw/`: Store raw, unmodified data (`dataset.csv`).
- `data/processed/`: Store any preprocessed data splits (e.g. `train.csv`, `test.csv`) if saved.
