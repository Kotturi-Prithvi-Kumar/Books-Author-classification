# 📚 Book Author Count Classification

> classification project predicting the number of authors of an article from its text.

## The Problem
Can writing style reveal how many people wrote a piece? Given article text, this project classifies the likely author count — a stylometry-flavored NLP task.

## The Data
Article text dataset (see `articles data/`) with article content and the number of authors as the target class.

## Approach
1. **EDA** — class balance, article length distributions per author-count class.
2. **Text preprocessing** — cleaning, tokenization, TF-IDF vectorization.
3. **Modeling** — train/test split; compared classifiers (e.g. Logistic Regression, Naive Bayes, Random Forest) with cross-validation.
4. **Evaluation** — accuracy, precision/recall per class, confusion matrix.

## Key Results
- **Best model:** [fill in]
- **Test accuracy:** [fill in]%
- **Most discriminative terms:** [fill in from your top TF-IDF features]

## Tech Stack
Python · Pandas · NumPy · Scikit-learn (TF-IDF) · Matplotlib · Seaborn · Jupyter

## Project Structure
```
├── No of Author (classification).ipynb   # Full workflow
└── articles data/                        # Dataset
```

## How to Run
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook "No of Author (classification).ipynb"
```
