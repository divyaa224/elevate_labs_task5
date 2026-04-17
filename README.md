# Task 5: Decision Trees and Random Forests — Heart Disease Prediction

## Objective

To implement and understand **Decision Tree** and **Random Forest** algorithms using **Heart Disease Dataset**, and evaluate model performance using classification metrics and cross-validation.

---

# Tools & Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Pickle

---

# Dataset Information

**Dataset:** heart.csv
**Problem Type:** Classification
**Target Variable:** target

Target Meaning:

* 0 → No Heart Disease
* 1 → Heart Disease

Features included:

* Age
* Sex
* Chest Pain Type
* Resting Blood Pressure
* Cholesterol
* Fasting Blood Sugar
* Rest ECG
* Maximum Heart Rate
* Exercise Induced Angina
* Oldpeak
* Slope
* CA
* Thal

---

# Step 1: Import and Preprocess Dataset

### What was done

* Dataset loaded using Pandas
* Checked dataset structure
* Checked missing values
* Checked duplicate values
* Data cleaned and prepared

### Findings

* Dataset contained numerical values
* No major missing values found
* Dataset was already well structured
* Duplicate values removed if present

### Learning

* Importance of dataset inspection
* Data cleaning techniques
* Preparing dataset for machine learning

---

# Step 2: Train-Test Split

### What was done

* Features and target separated
* Dataset split into training and testing sets
* 80% used for training
* 20% used for testing

### Findings

* Training dataset used for model learning
* Testing dataset used for evaluation
* Stratified split maintained class balance

### Learning

* Train-test split concept
* Importance of balanced dataset
* Avoiding overfitting

---

# Step 3: Decision Tree Model

### What was done

* Decision Tree classifier created
* Model trained using training data
* Predictions generated on test data

### Findings

* Decision Tree achieved good accuracy
* Model showed signs of overfitting
* Tree depth affected performance

### Learning

* Decision Tree algorithm
* Model training process
* Overfitting concept

---

# Step 4: Overfitting Analysis

### What was done

* Tree depth varied
* Training accuracy measured
* Testing accuracy measured
* Best depth selected

### Findings

* Higher depth increased overfitting
* Lower depth reduced overfitting
* Optimal depth improved performance

### Learning

* Overfitting concept
* Model tuning
* Hyperparameter tuning

---

# Step 5: Random Forest Model

### What was done

* Random Forest classifier created
* Multiple trees used
* Model trained and evaluated

### Findings

* Random Forest improved stability
* Reduced overfitting
* Accuracy slightly reduced but more reliable

### Learning

* Ensemble learning
* Random Forest algorithm
* Model generalization

---

# Step 6: Feature Importance

### What was done

* Feature importance calculated
* Important features identified
* Visualization created

### Findings

* Some features influenced prediction more
* Important medical attributes identified

### Learning

* Feature importance concept
* Model interpretability

---

# Step 7: Cross Validation

### What was done

* 5-fold cross validation applied
* Accuracy evaluated multiple times
* Average accuracy calculated

### Findings

* Model accuracy became stable
* Realistic performance obtained
* Overfitting reduced

### Learning

* Cross validation concept
* Model reliability
* Performance stability

---

# Step 8: Model Extraction using Pickle

### What was done

* Trained model saved using pickle
* Model exported for future use
* Model loaded and tested

### Findings

* Model successfully saved
* Model reusable without retraining
* Useful for deployment

### Learning

* Model persistence
* Pickle usage
* Model deployment preparation

---

# Overall Results

* Decision Tree model implemented
* Random Forest model implemented
* Overfitting controlled
* Feature importance identified
* Cross validation performed
* Model saved using pickle

---

# What I Learned

* Decision Tree algorithm
* Random Forest algorithm
* Overfitting concept
* Model tuning
* Feature importance
* Cross validation
* Model saving using pickle
* Machine learning workflow

---

# Conclusion

Decision Tree and Random Forest models were successfully implemented for heart disease prediction. Random Forest provided more stable and reliable performance. Cross validation helped verify model accuracy and reduce overfitting. Model extraction using pickle allows future predictions without retraining.

---

# Project Outcome

Successfully learned:

* Decision Tree
* Random Forest
* Overfitting control
* Cross validation
* Feature importance
* Model extraction using pickle

---

# Author

Divya Chaudhary
Heart Disease Prediction Project
