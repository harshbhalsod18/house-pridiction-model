# House Price Prediction using Machine Learning

## Project Overview

House Price Prediction is a Machine Learning project developed in Python that predicts the price of a house based on various features such as area, number of bedrooms, number of bathrooms, and location. The main goal of this project is to demonstrate how data preprocessing, feature engineering, and machine learning models can be used to build a predictive system.

This project follows a complete machine learning workflow including data loading, preprocessing, model training, and prediction. It is designed as a beginner-friendly AI/ML project and can be used as a reference for students who want to understand how machine learning models are implemented in real-world scenarios.

## Features

* Data preprocessing and cleaning
* Feature encoding for categorical data
* Machine Learning model training using Linear Regression
* Model saving and loading using Joblib
* House price prediction based on input features
* Modular and organized project structure

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Joblib
* Jupyter Notebook
* Visual Studio Code

## Project Structure

```
house-price-prediction
│
├── data
│   └── house_price.csv
│
├── models
│   └── linear_regression_model.joblib
│
├── src
│   ├── __init__.py
│   ├── data_processing.py
│   ├── train.py
│   └── predict.py
│
├── notebooks
│   └── exploratory_data_analysis.ipynb
│
├── requirements.txt
└── README.md
```

## Dataset

The dataset used in this project contains information about houses and their prices. The dataset includes the following features:

* Area (Square Feet)
* Number of Bedrooms
* Number of Bathrooms
* Location
* House Price

The dataset is preprocessed to convert categorical values such as location into numerical form using one-hot encoding so that the machine learning model can process the data effectively.

## Machine Learning Model

The model used in this project is **Linear Regression**, which is a supervised learning algorithm used for predicting continuous numerical values.

The model learns the relationship between input features (area, bedrooms, bathrooms, location) and the target variable (house price). After training, the model can estimate the price of a house based on new input values.

## How the Project Works

1. The dataset is loaded from the data folder.
2. Data preprocessing is performed including encoding categorical features.
3. The dataset is split into training and testing sets.
4. A Linear Regression model is trained using the training data.
5. The trained model is saved in the models folder.
6. The prediction script loads the trained model and predicts house prices for new inputs.

## Installation

To run this project on your system, follow the steps below.

Clone the repository:

```
git clone https://github.com/your-username/house-price-prediction.git
```

Navigate to the project folder:

```
cd house-price-prediction
```

Install the required libraries:

```
pip install -r requirements.txt
```

## Running the Project

Train the model:

```
python -m src.train
```

Run prediction:

```
python -m src.predict
```

After running the prediction script, the model will output the predicted house price based on the input values.

## Future Improvements

Some possible improvements for this project include:

* Implementing more advanced machine learning models such as Random Forest or Gradient Boosting
* Adding model evaluation metrics like R² Score and Mean Squared Error
* Creating a web interface using Streamlit or Flask
* Adding more features to the dataset for better predictions
* Deploying the model as an online prediction service

## Learning Outcomes

Through this project, the following machine learning concepts can be understood:

* Data preprocessing techniques
* Feature engineering
* Training supervised learning models
* Saving and loading trained models
* Building a structured machine learning project

## Author

Harsh Bhalsod

This project was created as part of a learning journey in Artificial Intelligence and Machine Learning using Python.
