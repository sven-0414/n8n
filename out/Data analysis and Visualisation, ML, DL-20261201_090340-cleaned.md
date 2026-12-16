# Machine Learning: Regression, Classification, and Clustering

## Overview of Machine Learning Tasks

### Definition of Supervised vs Unsupervised Learning

**Supervised learning** involves training a model on labeled data where both input features (x) and output labels (y) are known. The goal is to predict the label for new data points.

**Unsupervised learning** deals with unlabeled data, where the model tries to find hidden patterns or groupings in the data without knowing what the outcomes should be.

### Types of Problems

There are three main types of problems that machine learning models can solve:
1. **Regression**: Predicting continuous values (e.g., predicting house prices)
2. **Classification**: Predicting discrete categories (e.g., determining if a customer will churn)
3. **Clustering**: Finding groups or patterns in data without predefined labels

## Regression

### What is Regression?

**Regression** is a type of supervised learning where the target variable (label) is continuous, meaning it can take any value within a range. For example, predicting house prices, temperature, or sales figures.

In regression, we use input features (x) to predict numerical outputs (y). The model learns relationships between features and the target variable through training data.

### Multiple Features in Regression

While simple models may use only one feature, real-world problems often require multiple features. For instance, predicting house prices depends not just on area but also on district, balcony presence, distance from city center, year built, etc.

Linear regression can handle multiple features simultaneously:
- Each feature gets its own coefficient (weight)
- The model learns how much each feature contributes to the prediction
- Example coefficients: area adds about 48,000 per square meter, balcony adds about 146,000, distance from center subtracts about 109 per kilometer

### Why More Features Can Improve Predictions

Adding more relevant features helps the model understand complex relationships better. However, including irrelevant or "useless" features can actually hurt performance because they introduce noise and make training harder.

## Working with Text Data: One-Hot Encoding

### The Problem with Text Columns

Text columns like "district" cannot be directly used in machine learning models since these models only understand numbers. Simply assigning numbers to categories (e.g., center=1, luthagen=2, savia=3) creates artificial ordering that doesn't exist.

### One-Hot Encoding Solution

One-hot encoding converts categorical text data into numerical format by creating binary columns for each category:
- Each category becomes its own column
- Value 1 indicates presence of that category
- Value 0 indicates absence of that category

```python
# Example using pandas get_dummies function
import pandas as pd

# Sample data with district column
data = pd.DataFrame({'district': ['centrum', 'luthagen', 'savia']})
encoded_data = pd.get_dummies(data, columns=['district'])
print(encoded_data)
```

### When Not to Use One-Hot Encoding

If categories have a natural order (e.g., small, medium, large), numerical encoding might make sense instead of one-hot encoding.

## Data Splitting and Model Evaluation

### The Importance of Separating Training and Testing Data

It's crucial never to test on training data because:
- Models can memorize patterns in training data
- This leads to overfitting where the model performs well on known data but poorly on new, unseen data
- Real-world performance is measured by how well models generalize to new situations

### Proper Data Splitting Process

**Training Data**: ~80% of data used to train the model
**Test Data**: ~20% of data used for final evaluation (never seen during training)

This mimics real-world conditions where models encounter new data they've never seen before.

### Train-Validation-Test Split

For serious projects, we typically split data into three parts:
1. **Training Set**: Used to train the model
2. **Validation Set**: Used to tune hyperparameters and compare different models
3. **Test Set**: Used only once at the very end to report final performance

### Using train_test_split Function

```python
from sklearn.model_selection import train_test_split

# Split data into training and test sets
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

### Stratification for Classification Problems

When dealing with classification problems where certain classes are rare (e.g., only 17% of customers churn), we use stratification to ensure both training and test sets maintain the same proportion of each class.

```python
# Using stratify parameter for balanced splits
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, stratify=y)
```

## Classification Models

### Logistic Regression

Logistic regression is used for classification tasks despite its name including "regression." It:
- Outputs probabilities between 0 and 1
- Predicts the likelihood that a sample belongs to a particular class
- Uses a threshold (usually 0.5) to make final binary predictions

#### Key Characteristics:
- Fast to train and predict
- Works well on many problems
- Easy to explain (one weight per feature)
- Good baseline model to start with

#### Probability vs Binary Prediction:

For example, if a customer has a 45% probability of leaving:
- The model predicts they will stay (since 0.45 < 0.5)
- But this is still high risk information that web shops can use for targeted offers

### Decision Trees

Decision trees are flowchart-like models that make decisions based on feature values:
- Start with a question about features
- Follow branches based on answers to questions
- End at leaf nodes with final predictions

#### Advantages:
- Highly interpretable (can explain why a decision was made)
- Easy to visualize and communicate to stakeholders
- No need for scaling or preprocessing

#### Disadvantages:
- Can easily overfit by memorizing training data
- Deep trees are sensitive to small changes in data
- Need to control depth using parameters like `max_depth`

### K-Nearest Neighbors (KNN)

KNN is a simple yet effective classification algorithm:
- For a new sample, find the k most similar samples in training data
- Have these neighbors "vote" on the prediction
- The class with most votes wins

#### Key Characteristics:
- No learning phase (just stores training data)
- Prediction time is slow for large datasets
- Requires scaled features for accurate distance calculations
- Sensitive to choice of k value

#### Choosing K Value:
- k=1: Very sensitive to noise (overfitting risk)
- Large k: May oversimplify and miss important patterns
- Common approach: Try different values (like 5) and choose based on validation performance

## Clustering

### What is Clustering?

Clustering is an unsupervised learning technique where the algorithm finds natural groupings in data without any prior knowledge of what these groups should be.

### K-Means Clustering

K-means is the most common clustering method:
1. Choose number of clusters (k)
2. Randomly place k center points
3. Assign each data point to nearest cluster center
4. Move centers to mean position of assigned points
5. Repeat steps 3-4 until convergence

#### Example Application:
In a web shop, customers can be grouped by number of orders and average order value into meaningful segments like:
- Blue group: Low-order customers with small orders
- Orange group: Frequent buyers with high-value orders  
- Green group: Moderate activity customers

### Choosing K Value

A major challenge in clustering is selecting the appropriate number of clusters (k). The algorithm will form whatever number of groups you specify, but it's up to human judgment to determine if these groups are meaningful.

## Scaling Features

### Why Scaling Matters

Some machine learning algorithms measure distances between data points. If features have very different scales:
- A feature with large numbers (e.g., price in kronor) dominates
- Smaller-scale features become irrelevant
- This leads to biased predictions

### Standard Scaler Solution

Standard scaling transforms all features so they have:
- Mean of 0
- Standard deviation of 1
- Equal influence on distance calculations

```python
from sklearn.preprocessing import StandardScaler

# Scale features using standard scaler
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)
```

### When Scaling is Necessary

**Required for**: Distance-based algorithms (KNN, K-means, neural networks)
**Not Required for**: Tree-based algorithms (decision trees, random forests)

### Example of Scaling Impact

Consider three customers:
- Customer A: 10 orders, 500 kronor
- Customer B: 40 orders, 500 kronor  
- Customer C: 10 orders, 2500 kronor

Without scaling:
- Distance between A and B: 30 orders (large difference)
- Distance between A and C: 2000 kronor (huge difference)
- Model would think B is closer to A than C is to A

With scaling:
- Both features are treated equally in distance calculations
- Differences are compared fairly across all features

## Summary of Key Concepts

### Data Management Best Practices
1. Always separate training, validation, and test data
2. Never use test data during model development
3. Use stratification for imbalanced classification datasets
4. Implement proper data splitting with `train_test_split`

### Feature Handling
1. Convert text columns using one-hot encoding (`get_dummies`)
2. Understand when to use numerical vs categorical encoding
3. Be aware of feature selection importance

### Model Selection Strategy
1. Start simple (linear/logistic regression)
2. Compare multiple models on validation data
3. Choose based on performance and interpretability needs
4. Consider computational requirements for different algorithms

### Algorithm-Specific Requirements
- **Regression**: Usually doesn't require scaling, handles multiple features well
- **Classification**: Logistic regression is fast, decision trees are interpretable, KNN requires scaling
- **Clustering**: K-means requires scaling, need to choose appropriate k value

The key takeaway is that successful machine learning involves understanding not just algorithms but also proper data management, feature engineering, and model evaluation techniques.