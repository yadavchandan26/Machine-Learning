# Machine Learning

A collection of Jupyter Notebooks documenting practical experiments and learning in **machine learning**. The repository covers exploratory data analysis, data preprocessing, feature engineering, supervised learning, model evaluation, and visualisation across several datasets.

## Topics and experiments

| Notebook / folder | Focus |
|---|---|
| `ML-1.ipynb` | Titanic survival prediction as a binary classification problem, with preprocessing and classification metrics |
| `house_price_prediction.ipynb` | House-price regression, exploratory analysis, feature selection, model training, and evaluation |
| `spam-or-non-spam.ipynb` | Spam classification practice |
| `titanic_dataset.ipynb` | Titanic dataset exploration and modelling |
| `supervised_classification_competition.ipynb` | Supervised classification competition workflow |
| `diamonds-sns.ipynb` | Dataset exploration and visualisation with Seaborn |
| `data_visualization/visualization.ipynb` | Data visualisation practice |
| `bank-fraud-at-million-txn-scale-30009zr3.ipynb` | Bank-fraud modelling experiment |
| `data_visualization/` | Notebooks and related visualisation work |

## Machine learning workflow

The notebooks explore different parts of the typical ML process:

1. Load a dataset and inspect its columns and data quality.
2. Perform exploratory data analysis and visualisation.
3. Handle missing values and prepare numerical/categorical features.
4. Split data into training and testing sets.
5. Train suitable classification or regression models.
6. Evaluate models using relevant metrics such as accuracy, precision, recall, F1-score, R², and RMSE, depending on the task.

The exact workflow and algorithms vary by notebook; this repository is a learning collection rather than one unified application.

## Project structure

```
.
├── ML-1.ipynb
├── bank-fraud-at-million-txn-scale-30009zr3.ipynb
├── diamonds-sns.ipynb
├── house_price_prediction.ipynb
├── spam-or-non-spam.ipynb
├── supervised_classification_competition.ipynb
├── titanic_dataset.ipynb
└── data_visualization/
    └── visualization.ipynb
```

## Requirements

The notebooks use common Python data-science and machine-learning libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Some experiments may require additional packages depending on the notebook.

## Run

Clone the repository and start Jupyter from its root directory:

```bash
git clone https://github.com/yadavchandan26/Machine-Learning.git
cd Machine-Learning
jupyter notebook
```

Open the notebook you want to explore and run its cells in order. Some notebooks may require their dataset to be downloaded or configured separately.

## Tech Stack

Python · Jupyter Notebook · Pandas · NumPy · Matplotlib · Seaborn · scikit-learn

## Author

**Yadav Chandan** · [GitHub](https://github.com/yadavchandan26)

This repository grows alongside my machine-learning learning journey.