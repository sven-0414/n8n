# Machine Learning Overview

## What is Machine Learning?

### Definition
Machine learning is a method of teaching computers using examples instead of explicit rules. Rather than writing down every rule that governs how something works, we give computers lots of examples with correct answers and let them learn the underlying patterns.

### Code Example
```python
# This represents the core concept: giving examples to learn from
# Instead of writing rules like "if area > 100 then price = area * 5000"
# We show many examples of apartments with their actual prices
# and let the computer figure out the relationship
```

### Why It Matters
This approach allows computers to handle complex problems where it's difficult or impossible to write down all the rules manually. It's particularly useful for recognizing patterns in data, making predictions, and adapting to new situations.

## The Relationship Between AI, Machine Learning, and Deep Learning

### Box Model Explanation
Artificial Intelligence (AI) is the broadest category containing any computer program that appears to exhibit intelligent behavior. Machine learning is a subset of AI where programs learn from examples rather than following fixed rules. Deep learning is a subset of machine learning that uses neural networks with many layers.

### Key Concepts
- **AI**: All smart computer programs (including chess programs)
- **Machine Learning**: Programs that learn from examples (spam filters, recommendation systems)
- **Deep Learning**: Uses complex neural networks with many layers (face recognition, translation)

### Code Example
```python
# AI encompasses all these:
# - A calculator (fixed rules)
# - A self-driving car (uses ML/DL)
# - A chatbot (uses DL)
```

## How Machine Learning Works

### Traditional Programming vs Machine Learning
In traditional programming, you write explicit rules like: "if price > 1000 then give free shipping". In machine learning, you provide examples and let the computer figure out the rules itself.

### Model Creation
The result of the learning process is called a model - essentially the learned rules that allow predictions to be made.

### Code Example
```python
# Traditional programming approach
def calculate_shipping(price):
    if price > 1000:
        return "free"
    else:
        return "paid"

# Machine learning approach
# You provide many examples of prices and shipping costs
# The model learns the pattern automatically
```

## Real-World Applications

### Common Examples
Machine learning is everywhere in daily life:
- Spotify recommending songs
- Email spam filters
- Bank fraud detection
- Google Maps traffic predictions
- Phone face recognition
- Chatbots like ChatGPT

### Code Example
```python
# These applications all use machine learning models
# that make predictions based on data patterns
```

## Data Structure in Machine Learning

### Features and Labels
In machine learning datasets:
- **Features (X)**: The input variables used to make predictions (like apartment area, district, balcony)
- **Labels/Target (Y)**: What we want to predict (like apartment price)

### Code Example
```python
# Example dataset structure
import pandas as pd

# Features (X) - inputs
features = {
    'area': [60, 80, 100],
    'district': ['A', 'B', 'C'],
    'balcony': [True, False, True]
}

# Label (Y) - what we want to predict
label = [2500000, 3500000, 4500000]

# This becomes a table where each row is an example
df = pd.DataFrame(features)
df['price'] = label
```

## Types of Machine Learning

### Supervised Learning
The most common type where every training example comes with the correct answer.

#### Characteristics:
- Each example has both features (X) and labels (Y)
- Similar to a student practicing with old exams that have answers
- Used for prediction tasks

#### Code Example
```python
# Supervised learning example
# We have apartments with their actual prices
# The model learns the relationship between features and price
from sklearn.linear_model import LinearRegression

# X = features, Y = labels
X_train = [[60], [80], [100]]  # areas
Y_train = [2500000, 3500000, 4500000]  # prices

model = LinearRegression()
model.fit(X_train, Y_train)  # Learn the relationship
```

### Unsupervised Learning
When examples don't come with correct answers - the model must find patterns on its own.

#### Characteristics:
- No labels provided in training data
- Used for exploration and discovery
- Common tasks: clustering (grouping similar items), anomaly detection

#### Code Example
```python
# Unsupervised learning example
# Group customers based on purchasing behavior without knowing groups beforehand
from sklearn.cluster import KMeans

# We only have features, no labels
X = [[100, 20], [150, 30], [80, 15]]  # spending and frequency

model = KMeans(n_clusters=2)
model.fit(X)  # Finds natural groupings
```

### Reinforcement Learning
Learning through trial and error with rewards or penalties.

#### Characteristics:
- Learns by interacting with an environment
- Gets feedback in the form of rewards/penalties
- Used for games, robotics, autonomous systems

## Supervised Learning: Regression vs Classification

### Regression Problems
Answers are numbers on a continuous scale.

#### Examples:
- Predicting apartment prices
- Estimating bus arrival times
- Forecasting sales amounts

#### Code Example
```python
# Regression - predicting continuous values
from sklearn.linear_model import LinearRegression

# Predicting numeric values like price, time, amount
X = [[60], [80], [100]]  # areas
Y = [2500000, 3500000, 4500000]  # prices

model = LinearRegression()
model.fit(X, Y)
prediction = model.predict([[75]])  # Predicts price for 75 sqm apartment
```

### Classification Problems
Answers are categories from a fixed set.

#### Examples:
- Spam vs not spam email
- Digit recognition (0-9)
- Customer churn prediction (yes/no)

#### Code Example
```python
# Classification - predicting categories
from sklearn.ensemble import RandomForestClassifier

# Predicting discrete categories
X = [[60, 1], [80, 0], [100, 1]]  # area and balcony indicator
Y = ['spam', 'not spam', 'spam']  # labels

model = RandomForestClassifier()
model.fit(X, Y)
prediction = model.predict([[70, 1]])  # Predicts if new email is spam
```

## Problem-Solving Process in Machine Learning

### The Seven-Step Workflow
1. **Ask a clear question** - Define what you want to predict
2. **Collect data** - Get examples with features and labels (often from databases)
3. **Clean and prepare data** - Fix missing values, convert text to numbers, remove irrelevant columns
4. **Split into training and test sets** - Reserve some data for final testing
5. **Train a model** - Let the computer learn from examples
6. **Evaluate** - Check if predictions are good enough
7. **Use and monitor** - Deploy model and continuously check performance

### Code Example
```python
# Complete workflow example
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error

# Step 1: Ask question - predict apartment prices
# Step 2: Collect data (from database)
data = pd.read_csv('apartments.csv')  # Has area, district, price columns

# Step 3: Clean data
data = data.dropna()  # Remove missing values
data['district_encoded'] = pd.get_dummies(data['district'])  # Convert to numbers

# Step 4: Split data
X = data[['area', 'district_encoded']]
Y = data['price']
X_train, X_test, Y_train, Y_test = train_test_split(X, Y, test_size=0.2)

# Step 5: Train model
model = LinearRegression()
model.fit(X_train, Y_train)

# Step 6: Evaluate
predictions = model.predict(X_test)
mse = mean_squared_error(Y_test, predictions)

# Step 7: Use model
new_apartment = [[75, 1]]  # 75 sqm, district 1
predicted_price = model.predict(new_apartment)
```

### Time Investment
In real projects, data collection and cleaning often take much more time than training the model itself. Data scientists typically spend most of their time getting and preparing good quality data.

## The Model Creation Process

### Creating a Model (Linear Regression Example)
The simplest machine learning model is linear regression, which finds the best-fitting straight line through data points.

#### Key Concepts:
- **Slope**: How much the dependent variable changes for each unit change in the independent variable
- **Intercept**: Where the line crosses the y-axis
- **Best fit**: Line that minimizes total distance to all data points

### Code Example
```python
# Simple linear regression example
import matplotlib.pyplot as plt
import numpy as np
from sklearn.linear_model import LinearRegression

# Sample apartment data
areas = np.array([60, 80, 100]).reshape(-1, 1)
prices = np.array([2500000, 3500000, 4500000])

# Create and train model
model = LinearRegression()
model.fit(areas, prices)

# Get the learned parameters
slope = model.coef_[0]      # How much price increases per sqm
intercept = model.intercept_  # Price when area is 0

print(f"Price = {intercept} + {slope} * area")
```

## Model Evaluation and Limitations

### The "All Models Are Wrong" Principle
As statistician George Box said, "All models are wrong, but some are useful." This means:
- No model perfectly represents reality
- Models are always simplifications of complex phenomena
- The goal is to find a model that's good enough for the intended purpose

### Accuracy vs Utility
The usefulness of a model depends on how much error is acceptable for the specific application:
- A model off by 200,000 crowns might be fine for website price estimates
- But terrible for bank mortgage decisions

### Code Example
```python
# Model evaluation example
from sklearn.metrics import mean_absolute_error, r2_score

# After training our model
predictions = model.predict(X_test)

# Evaluate performance
mae = mean_absolute_error(Y_test, predictions)  # Average error
r2 = r2_score(Y_test, predictions)  # How well it explains variance

print(f"Average error: {mae}")
print(f"R-squared score: {r2}")
```

## Tools and Libraries

### Essential Python Libraries
- **Pandas**: For working with tabular data (like CSV files)
- **Scikit-learn**: Main library for classical machine learning algorithms
- **Matplotlib**: For creating charts and visualizations

### Installation Example
```bash
pip install pandas scikit-learn matplotlib
```

### Importing Libraries
```python
import pandas as pd
from sklearn.linear_model import LinearRegression
import matplotlib.pyplot as plt
```

## Model Workflow Pattern

### Standard Three-Step Process
All machine learning models follow the same basic workflow:
1. **Create** - Initialize the model
2. **Fit** - Train the model on data (learn from examples)
3. **Predict** - Use the trained model to make new predictions

### Code Example
```python
# Generic model pattern that works for all scikit-learn models
from sklearn.linear_model import LinearRegression
from sklearn.tree import DecisionTreeRegressor

# Create model
model = LinearRegression()  # or DecisionTreeRegressor()

# Fit - learn from data
model.fit(X_train, Y_train)

# Predict - make new predictions
predictions = model.predict(X_new)
```

### Model Swapping
Because all models follow the same interface, you can easily swap between different algorithms:
```python
# Same code works with different models
# Just change this line:
model = LinearRegression()  # or DecisionTreeRegressor() or RandomForestRegressor()

# Everything else stays the same
model.fit(X_train, Y_train)
predictions = model.predict(X_test)
```

## Key Takeaways

### Core Principles
1. Machine learning teaches computers to learn from examples instead of explicit rules
2. Supervised learning uses examples with correct answers for training
3. Features (X) are used to predict labels (Y)
4. Data quality is crucial - "garbage in, garbage out"
5. Models are approximations that may be wrong but can still be useful

### Practical Applications
- Predictions based on patterns found in historical data
- Automation of complex decision-making processes
- Discovery of hidden patterns and relationships in data
- Continuous learning and adaptation to new situations

This foundational knowledge sets the stage for understanding more advanced machine learning concepts and practical implementation using Python libraries.