# IMDb Movie Rating Prediction

## Overview

This project predicts IMDb movie ratings using machine learning techniques based on movie metadata such as genre, director, cast, duration, year of release, and number of votes.

The objective is to compare multiple regression algorithms and identify the most effective model for predicting movie ratings.

---

## Dataset

- Source: IMDb Movie Dataset
- Original Records: 15,509 movies
- Processed Records: ~7,558 movies
- Target Variable: IMDb Rating

### Features Used

- Year
- Votes
- Duration
- Genre Mean Rating
- Director Encoding
- Actor 1 Encoding
- Actor 2 Encoding
- Actor 3 Encoding

---

## Project Workflow

1. Data Collection
2. Data Cleaning & Preprocessing
3. Feature Engineering
4. Model Training
5. Hyperparameter Tuning
6. Model Evaluation
7. Performance Comparison

---

## Machine Learning Models

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- XGBoost Regressor
- LightGBM Regressor

---

## Results

| Model              |   MAE |   MSE | R² Score |
|--------------------|------:|------:|---------:|
| Linear Regression  | 0.521 | 0.489 | 0.741    |
| Random Forest      | 0.265 | 0.192 | 0.898    |
| Gradient Boosting  | 0.326 | 0.238 | 0.874    |
| LightGBM           | 0.248 | 0.180 | 0.905    |
| XGBoost            | 0.230 | 0.166 | **0.912** |

### Best Model

**XGBoost Regressor**

- Lowest prediction error
- Highest R² score
- Better handling of nonlinear relationships

---

## Repository Structure

```text
IMDb-Movie-Rating-Prediction/
│
├── notebooks/
│   └── imdb_rating_prediction.ipynb
│
├── data/
│   └── imdb_movies_dataset.csv
│
├── reports/
│   └── IMDb_Movie_Rating_Prediction_Report.pdf
│
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

## Installation

Clone the repository:

```bash
git clone https://github.com/Subhra0309/IMDb-Movie-Rating-Prediction.git
```
Move into the project directory:

```bash
cd IMDb-Movie-Rating-Prediction
```
Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Open and run:

```bash
jupyter notebook notebooks/imdb_rating_prediction.ipynb
```

---

## Future Improvements

- NLP-based movie description analysis
- Deep Learning approaches
- Movie recommendation system integration

---

## Author

**Subhrajit Jana**

M.Sc. Computer Science  
Ramakrishna Mission Vivekananda Educational and Research Institute

GitHub: https://github.com/Subhra0309

Email: subhrajitjana2018@gmail.com

