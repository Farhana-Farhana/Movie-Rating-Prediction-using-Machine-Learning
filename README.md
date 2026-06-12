# Movie Rating Prediction using Machine Learning

Movie ratings are an important indicator of audience reception and overall movie quality. Predicting movie ratings based on metadata can help production companies, streaming platforms, and viewers understand the factors that contribute to successful films.

This project uses Machine Learning techniques to predict IMDb movie ratings using features such as genre, director, runtime, votes, revenue, and metascore. Multiple regression algorithms are implemented and compared to determine the most effective model.

The project evaluates the performance of:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

and identifies the best-performing model using regression evaluation metrics.

---

## Objectives

- Analyze movie metadata from the IMDb Movie Dataset.
- Perform data preprocessing and feature engineering.
- Train multiple regression models.
- Compare model performance.
- Predict IMDb ratings for unseen movies.
- Visualize model performance using plots.

---

## Dataset

The project uses the IMDb Movie Dataset.

### Features Used

| Feature | Description |
|----------|------------|
| Genre | Movie genres |
| Director | Director name |
| Runtime (Minutes) | Duration of movie |
| Votes | Number of IMDb votes |
| Revenue (Millions) | Revenue generated |
| Metascore | Critic review score |

### Target Variable

| Target |
|----------|
| Rating |

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## Machine Learning Models

### Linear Regression

A statistical regression algorithm that models the relationship between input features and the target variable.

#### Advantages

- Simple
- Fast
- Easy to interpret

---

### Decision Tree Regressor

A tree-based regression algorithm that learns decision rules from the data.

#### Advantages

- Captures non-linear relationships
- Easy visualization

---

### Random Forest Regressor

An ensemble learning algorithm that combines multiple decision trees to improve prediction accuracy.

#### Advantages

- High predictive performance
- Reduces overfitting
- Robust and reliable

---

## Project Workflow

### 1. Data Loading

Load the IMDb Movie Dataset.

### 2. Data Exploration

- Dataset shape
- Missing values
- Feature analysis

### 3. Data Preprocessing

- Missing value handling
- Feature scaling
- One-Hot Encoding

### 4. Model Training

Train:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

### 5. Model Evaluation

Evaluate using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### 6. Prediction

Predict movie ratings using the best-performing model.

---

## Results

| Model | Performance |
|---------|---------|
| Linear Regression | Good |
| Decision Tree Regressor | Moderate |
| Random Forest Regressor | Best |

### Best Performing Model

✅ **Random Forest Regressor**

Random Forest achieved the highest R² Score and demonstrated the most accurate prediction capability among the tested models.

---

## Sample Prediction

### Input

| Feature | Value |
|----------|---------|
| Genre | Action, Adventure |
| Director | Christopher Nolan |
| Runtime | 150 Minutes |
| Votes | 1,000,000 |
| Revenue | 800 Million |
| Metascore | 85 |

### Output

```text
Predicted Rating: 8.47
```

---

## Visualizations

### Model Comparison

Compares the performance of Linear Regression, Decision Tree, and Random Forest models.

![Model Comparison](rating_prediction_comparison.png)

---

### Actual vs Predicted Ratings

Shows how closely the predicted ratings match actual IMDb ratings.

![Actual vs Predicted](actual_vs_predicted.png)

---

## Future Improvements

- Hyperparameter Tuning
- Cross Validation
- XGBoost Regressor
- LightGBM Regressor
- Feature Importance Analysis
- Streamlit Web Application
- Movie Recommendation System Integration

---

## Applications

- Movie Analytics
- Streaming Platforms
- Audience Trend Analysis
- Revenue Prediction Systems
- Entertainment Industry Insights

---

## Conclusion

This project demonstrates the application of Machine Learning techniques in predicting IMDb movie ratings using movie metadata. Multiple regression algorithms were implemented and compared, with Random Forest Regressor achieving the best overall performance. The project highlights the importance of data preprocessing, feature engineering, and model evaluation in building accurate predictive models.

---
⭐ If you found this project useful, consider giving it a star.
