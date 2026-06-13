# Titanic Survival Prediction

## Project Overview

This project aims to predict whether a passenger survived the Titanic disaster using machine learning classification algorithms. The dataset contains passenger information such as age, gender, passenger class, fare, family size, and embarkation port. The objective is to build and evaluate predictive models that can classify passengers as survived or not survived.

## Dataset

The dataset used is the Titanic dataset, which includes the following features:

* **Survived** – Target variable (0 = Did Not Survive, 1 = Survived)
* **Pclass** – Passenger class
* **Sex** – Gender
* **Age** – Passenger age
* **Fare** – Ticket fare
* **Embarked** – Port of embarkation
* **FamilySize** – Engineered feature representing family members aboard

## Project Workflow

### 1. Data Preprocessing

* Handled missing values
* Encoded categorical variables
* Created the `FamilySize` feature
* Scaled numerical features where appropriate
* Split the dataset into training and testing sets

### 2. Exploratory Data Analysis (EDA)

* Analyzed passenger demographics
* Examined survival rates across different features
* Identified relationships between variables and survival

### 3. Model Development

The following classification models were implemented:

* Decision Tree Classifier
* Random Forest Classifier

### 4. Hyperparameter Tuning

GridSearchCV with 5-fold Cross Validation was used to identify optimal hyperparameters for:

* Decision Tree Classifier
* Random Forest Classifier

### 5. Model Evaluation

Models were evaluated using:

* Accuracy Score
* F1 Score
* Cross Validation Score
* Train-Test Performance Gap

## Results

| Model               | Train Accuracy | Test Accuracy | F1 Score | CV Score |
| ------------------- | -------------- | ------------- | -------- | -------- |
| Decision Tree       | 98.31%         | 80.45%        | 0.7482   | 0.7684   |
| Tuned Decision Tree | 84.69%         | 75.98%        | 0.6560   | 0.8161   |
| Random Forest       | 98.31%         | 79.89%        | 0.7313   | 0.7895   |
| Tuned Random Forest | 86.10%         | 79.89%        | 0.7000   | 0.8288   |

## Key Findings

* The baseline Decision Tree achieved the highest test accuracy and F1-score.
* Both baseline models showed signs of overfitting due to large train-test performance gaps.
* Hyperparameter tuning reduced overfitting and improved model stability.
* The Tuned Random Forest achieved the highest cross-validation score, indicating better generalization to unseen data.
* The train-test gap of the Tuned Random Forest was significantly lower than the baseline models, demonstrating improved robustness.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

## Skills Demonstrated

* Data Cleaning and Preprocessing
* Feature Engineering
* Exploratory Data Analysis
* Classification Modeling
* Hyperparameter Tuning with GridSearchCV
* Cross Validation
* Model Evaluation and Selection
