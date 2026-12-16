# House Price Prediction Using Linear Regression

## 1. Project Overview
The House Price Prediction project uses Machine Learning and Linear Regression to predict house prices based on different property features.

The user can enter house details such as area, number of bedrooms, bathrooms, and house age. The trained Linear Regression model predicts the estimated house price based on the given input.

## 2. Objectives
- To understand the concept of Linear Regression.
- To analyze house-related datasets using Python.
- To train a Machine Learning model.
- To predict house prices based on user input.
- To understand the relationship between house features and prices.

## 3. Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## 4. Dataset Description

The dataset contains the following features:

| Feature | Description |
|---|---|
| Area | Total area of the house |
| Bedrooms | Number of bedrooms |
| Bathrooms | Number of bathrooms |
| House_Age | Age of the house |
| Price | Actual price of the house |

## 5. Machine Learning Algorithm

**Linear Regression**

Linear Regression is a supervised Machine Learning algorithm used to predict continuous numerical values.

It identifies the relationship between independent variables (house features) and the dependent variable (house price).

Formula:

Price = b0 + b1X1 + b2X2 + b3X3 + b4X4

Where:
- b0 = Intercept
- X1 = Area
- X2 = Bedrooms
- X3 = Bathrooms
- X4 = House Age
- b1, b2, b3, b4 = Model coefficients

## 6. Project Workflow

1. Import required Python libraries.
2. Load the house price dataset.
3. Explore and understand the dataset.
4. Check and handle missing values.
5. Select input and output features.
6. Split the dataset into training and testing data.
7. Train the Linear Regression model.
8. Predict house prices.
9. Evaluate model performance.
10. Get house details from the user and predict the price.

## 7. User Input and Prediction

The program accepts the following details from the user:

- House Area
- Number of Bedrooms
- Number of Bathrooms
- House Age

Based on these inputs, the trained model predicts the estimated house price.

## 8. Installation

Install the required libraries using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## 9. How to Run the Project

1. Download or clone the project.
2. Open the project in Jupyter Notebook or Google Colab.
3. Load the dataset.
4. Run all the code cells.
5. Enter the house details when prompted.
6. View the predicted house price.

## 10. Expected Output

```text
HOUSE PRICE PREDICTION
----------------------
Enter House Area: 2000
Enter Number of Bedrooms: 3
Enter Number of Bathrooms: 2
Enter House Age: 5

Predicted House Price: [Predicted Value]
```

*Note: The predicted value depends on the dataset and the trained model.*

## 11. Applications

- Real estate price estimation.
- Property price analysis.
- Helping buyers understand estimated property values.
- Understanding Machine Learning prediction techniques.

## 12. Conclusion

This project demonstrates how Linear Regression can be used to predict house prices based on property features. It provides practical knowledge of Python, Data Analysis, and Machine Learning.

The project also helps understand how user input can be used to generate predictions using a trained Machine Learning model.

---
**Project Title:** House Price Prediction Using Linear Regression

**Algorithm:** Linear Regression

**Language:** Python
