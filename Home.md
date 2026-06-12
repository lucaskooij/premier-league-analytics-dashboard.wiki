Welcome to the premier-league-analytics-dashboard wiki!

# Prediction Methodology

## Overview

This project explores whether historical Premier League match statistics can be used to predict match outcomes. By analyzing data such as goals, shots, shots on target, fouls, corners, and disciplinary records, the project investigates the relationship between team performance metrics and match results.

The goal was not only to identify patterns within the data but also to apply concepts from data science, linear algebra, and optimization to better understand how match outcomes can be modeled mathematically.

---

# Data Representation

Each match is represented as a vector of numerical features, including:

* Goals scored
* Shots
* Shots on target
* Corners
* Fouls
* Yellow cards
* Red cards

When combined, these feature vectors form a matrix where:

* **Rows** represent individual matches
* **Columns** represent match statistics

This structure allows the dataset to be analyzed using mathematical and machine learning techniques.

---

# Similarity Analysis

One approach used in this project was measuring similarity between matches using **Euclidean Distance (L2 Norm)**.

### Formula

```math
||x_1 - x_2||
```

Where:

* **x₁** = Feature vector for Match 1
* **x₂** = Feature vector for Match 2

### Why Use Euclidean Distance?

* Captures overall similarity between matches
* Places greater emphasis on larger statistical differences
* Commonly used in machine learning and optimization problems

The assumption is that matches with similar statistical profiles may produce similar outcomes.

---

# Prediction Model

A weighted prediction model was explored using matrix multiplication.

### Formula

```math
y = w^T x
```

Where:

* **x** = Match feature vector
* **w** = Learned feature weights
* **y** = Predicted outcome score

### Interpretation

* Positive values favor a **Home Win**
* Negative values favor an **Away Win**
* Values near zero indicate a potentially balanced match or draw

This approach provides a simple and interpretable method for understanding how different match statistics contribute to outcomes.

---

# Optimization

To determine the most effective weights, the prediction problem can be expressed as an optimization problem.

### Objective Function

```math
\min ||Aw - b||
```

Where:

* **A** = Match statistics matrix
* **w** = Weight vector
* **b** = Match outcomes vector

The objective is to find the set of weights that minimizes prediction error across historical matches.

### Why Optimization Matters

Optimization allows the model to:

* Learn from historical data
* Reduce prediction error
* Identify the most influential statistics
* Generate more accurate outcome estimates

---

# Dashboard Integration

After data cleaning and analysis in Python, the processed dataset was imported into Power BI to create an interactive dashboard.

The dashboard includes:

* Team performance comparisons
* Match outcome distributions
* Home vs away analysis
* Scoring trends
* Interactive filters and KPIs

This allows users to explore patterns visually and gain insights from the underlying data.

---

# Limitations

While the project demonstrates useful analytical techniques, several limitations exist:

* Assumes mostly linear relationships
* Does not account for injuries or player availability
* Does not include tactical or managerial factors
* Relies on historical match statistics
* External match conditions are not considered

Because of these limitations, the model should be viewed as an analytical tool rather than a fully accurate prediction engine.

---

# Future Improvements

Potential future enhancements include:

* Logistic Regression
* Random Forest Models
* XGBoost
* Real-Time Data Integration
* Rolling Team Form Metrics
* Pre-Match Prediction Models
* Automated Dashboard Refreshes

These additions could improve predictive performance and create a more robust analytics platform.

---

# Key Skills Demonstrated

* Python Programming
* Data Cleaning
* Feature Engineering
* Data Analysis
* Power BI
* Data Visualization
* Linear Algebra Applications
* Optimization Techniques
* Sports Analytics
* Business Intelligence
