# Machine Learning Overview

## Supervised vs Unsupervised Learning

### What is Machine Learning?
Machine learning equals learning rules from examples. Features (x) are used to predict labels (y). This approach allows models to make predictions based on patterns they learn from training data.

### Types of Problems in ML
- **Supervised Learning**: The model learns from input-output pairs where the correct answers (labels) are known.
  - **Regression**: Predicts numerical values (e.g., house price, number of visitors)
  - **Classification**: Predicts categorical labels (e.g., customer will leave or stay, spam/not spam)
- **Unsupervised Learning**: Finds patterns or groups without knowing the correct answers.
  - **Clustering**: Groups similar data points together without predefined categories

### Supervised vs Unsupervised Learning
Supervised learning uses labeled training data to predict outcomes, while unsupervised learning discovers hidden patterns in unlabeled data.

```python
# Example of supervised learning with regression
from sklearn.linear_model import LinearRegression
import pandas as pd

# Training data with features and labels
X_train = [[100], [150], [200]]  # Area in square meters
y_train = [300000, 450000, 600000]  # Prices in kronor

model = LinearRegression()
model.fit(X_train, y_train)

# Predict new value
X_new = [[120]]
prediction = model.predict(X_new)
print(prediction)  # Output: predicted price for 120m² apartment
```

## Features vs Labels

### Definition
- **Features (x)**: Input variables or information used to make predictions
- **Labels (y)**: The target variable we want to predict (output)

### Example
If predicting house prices:
- Features might include area, district, balcony presence, distance from center
- Label would be the price of the house

```python
# Feature vs label distinction
data = {
    'area': [100, 150, 200],
    'district': ['center', 'luthagen', 'savia'],
    'price': [300000, 450000, 600000]
}

# Features are area and district
# Label is price

X = data[['area', 'district']]  # Features
y = data['price']  # Label
```

## Regression Analysis

### Understanding Regression Models
Linear regression can use multiple features simultaneously. Each feature gets a coefficient (weight) that shows its influence on the prediction.

### Coefficient Interpretation
When adding more features, coefficients change because the model can now separate effects:
- Area coefficient increased from 38,000 to 48,000 when distance was included
- This happens because big apartments are often further out, so area alone had to explain that

```python
# Multiple feature regression example
import pandas as pd
from sklearn.linear_model import LinearRegression

# Sample data with multiple features
data = {
    'area': [100, 150, 200, 120],
    'distance_from_center': [2, 5, 8, 3],  # kilometers
    'balcony': [0, 1, 1, 0],  # binary indicator
    'price': [300000, 450000, 600000, 350000]
}

df = pd.DataFrame(data)

# Multiple features regression
X = df[['area', 'distance_from_center', 'balcony']]
y = df['price']

model = LinearRegression()
model.fit(X, y)

print(f"Area coefficient: {model.coef_[0]:.2f}")
print(f"Distance coefficient: {model.coef_[1]:.2f}")
print(f"Balcony coefficient: {model.coef_[2]:.2f}")
```

### Feature Selection Considerations
- More useful features usually improve model performance
- Useless features can hurt performance
- Choosing relevant features is a significant part of the job

## Handling Text Features

### Problem with Text Data
Text columns like district cannot be directly used in models because models only understand numbers.

### One-Hot Encoding Solution
One-hot encoding converts text categories into binary columns (0 or 1). Each category gets its own column.

### Why Not Just Number Categories?
Numbering categories creates artificial ordering that doesn't exist:
- If we number center=1, luthagen=2, savia=3, the model thinks savia is "three times" center
- This introduces false relationships between categories

```python
import pandas as pd

# Sample data with text column
data = {
    'district': ['center', 'luthagen', 'savia', 'center'],
    'price': [300000, 450000, 600000, 350000]
}

df = pd.DataFrame(data)

# One-hot encoding
df_encoded = pd.get_dummies(df, columns=['district'])
print(df_encoded)
```

Output:
```
   price  district_center  district_luthagen  district_savia
0  300000                1                  0               0
1  450000                0                  1               0
2  600000                0                  0               1
3  350000                1                  0               0
```

### When Numerical Ordering Makes Sense
When categories have a natural order, numerical encoding can be appropriate:
- Small, Medium, Large (1, 2, 3)
- Low, Medium, High (1, 2, 3)

## Data Splitting and Validation

### Importance of Data Isolation
Never test on training data - this leads to overfitting where the model memorizes instead of learning.

### Proper Data Splitting Process
- **Training data** (~80%): Used for model learning
- **Validation data** (~10-20%): Used for comparing models and choosing settings  
- **Test data** (~10-20%): Used only once at the very end to report final performance

### Key Principles
- Model must never see test data during training
- Test data represents real-world scenarios
- If model performs well on training but poorly on test, it has overfitted

```python
from sklearn.model_selection import train_test_split
import numpy as np

# Sample dataset
X = np.array([[1], [2], [3], [4], [5], [6], [7], [8], [9], [10]])
y = np.array([2, 4, 6, 8, 10, 12, 14, 16, 18, 20])

# Split data (20% test size)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

print(f"Training samples: {len(X_train)}")
print(f"Test samples: {len(X_test)}")
```

### Stratified Splitting for Classification
When dealing with imbalanced classes (like churn data where only 17% of customers left), use stratification to maintain class proportions in both training and test sets.

```python
# Stratified split example
from sklearn.model_selection import train_test_split

# For classification problems with imbalanced classes
y = [0, 0, 0, 0, 1]  # 4 non-churners, 1 churner
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)
```

## Classification Models

### Logistic Regression
- Despite the name "regression," it's used for classification problems
- Outputs probability of belonging to each class (always sums to 1)
- Uses threshold (usually 0.5) to make final predictions
- Linear regression approach with probability outputs

```python
from sklearn.linear_model import LogisticRegression
from sklearn.datasets import make_classification

# Create sample data
X, y = make_classification(n_samples=100, n_features=2, n_redundant=0, 
                          n_informative=2, n_clusters_per_class=1, random_state=42)

# Logistic regression model
model = LogisticRegression()
model.fit(X, y)

# Predict probability for new sample
new_sample = [[0.5, 0.5]]
probabilities = model.predict_proba(new_sample)
prediction = model.predict(new_sample)

print(f"Probabilities: {probabilities}")
print(f"Prediction: {prediction}")
```

### Decision Trees
- Works like a flowchart of yes/no questions (20 questions game style)
- Learns which questions split the data best
- Easy to interpret and explain decisions
- Can be visualized and shown to stakeholders

```python
from sklearn.tree import DecisionTreeClassifier

# Decision tree model
tree_model = DecisionTreeClassifier(max_depth=3, random_state=42)
tree_model.fit(X_train, y_train)

# Tree structure can be visualized with:
# from sklearn.tree import export_text
# tree_rules = export_text(tree_model, feature_names=['feature1', 'feature2'])
```

### K-Nearest Neighbors (KNN)
- Simplest idea: find k most similar training examples to new data point
- Similarity measured by distance in feature space
- Prediction made by voting among neighbors
- No learning phase - just stores training data

```python
from sklearn.neighbors import KNeighborsClassifier

# KNN model with k=5
knn_model = KNeighborsClassifier(n_neighbors=5)
knn_model.fit(X_train, y_train)

# Make prediction
prediction = knn_model.predict([[0.5, 0.5]])
print(f"Prediction: {prediction}")
```

### Model Comparison Process
1. Use training data to learn models
2. Use validation data to compare different models/settings
3. Use test data only once at end for final performance report

## Clustering Analysis

### Unsupervised Learning Approach
Clustering finds groups in data without knowing what the groups should be.

### K-Means Algorithm
- **K**: Number of groups to find (user-specified)
- **Process**: 
  1. Randomly place k center points
  2. Assign each data point to nearest center
  3. Move centers to group averages
  4. Repeat until convergence

```python
from sklearn.cluster import KMeans
import matplotlib.pyplot as plt

# Sample customer data
customers = [[10, 50], [15, 60], [20, 70], [5, 30], [8, 40]]

# Apply K-means clustering with k=3
kmeans = KMeans(n_clusters=3, random_state=42)
clusters = kmeans.fit_predict(customers)

print(f"Cluster assignments: {clusters}")
```

### Human Interpretation Required
Clustering algorithms don't interpret results automatically - humans must:
- Look at resulting groups
- Give meaningful names to clusters
- Understand business implications

## Data Scaling

### Why Scaling Matters
Models that measure distance (KNN, KMeans) can be misled by features with different scales.

### Example Problem
If one feature has values 10 orders and another has 500 kronor:
- Distance-based models will think 500 kronor is much more important than 10 orders
- Features are compared by raw numerical value, not relative importance

```python
from sklearn.preprocessing import StandardScaler
import numpy as np

# Sample data with different scales
data = np.array([[10, 500], [20, 1000], [15, 750]])  # orders, kronor

# Scaling to mean=0 and similar spread
scaler = StandardScaler()
scaled_data = scaler.fit_transform(data)

print("Original data:")
print(data)
print("\nScaled data:")
print(scaled_data)
```

### Which Models Need Scaling?
- **Distance-based models**: KNN, KMeans, Neural Networks
- **Linear/Logistic Regression**: Often helpful but not required
- **Tree-based models**: Don't need scaling (they compare one feature at a time)

## Model Selection Guidelines

### Starting Simple
1. Begin with simple models (linear/logistic regression)
2. Establish baseline performance
3. Add complexity only if needed

### Model Suitability
- **Linear/Logistic Regression**: Fast, interpretable, good baseline
- **Decision Trees**: Easy to explain decisions to stakeholders
- **KNN**: Simple concept, works well with small datasets
- **Neural Networks**: Powerful for complex data (images, text) but often overkill for simple tables

### Evaluation Process
- Try multiple models
- Compare on validation data
- Select best performing model based on validation scores
- Final evaluation only on test data once

## Summary of Key Concepts

### Data Handling
1. **One-hot encoding** for text features using `pd.get_dummies()`
2. **Train/test split** with `train_test_split()` function
3. **Stratified splitting** for classification problems

### Model Types
1. **Regression**: Predict numerical values
2. **Classification**: Predict categories (logistic regression, decision trees, KNN)
3. **Clustering**: Find groups without labels (K-means)

### Data Management
1. **Never test on training data**
2. **Use three data splits**: train/validation/test
3. **Scale features** for distance-based algorithms

### Key Terminology
- **Features**: Input variables used for prediction
- **Labels**: Target variable to predict
- **Overfitting**: When model memorizes training data instead of learning patterns
- **Validation**: Intermediate step for comparing models and settings
- **Test**: Final performance measurement on unseen data