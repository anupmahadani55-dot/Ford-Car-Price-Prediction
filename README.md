# Ford Car Price Prediction

Hi, this is my machine learning project in which I tried to predict the price of used Ford cars using Python.

I worked on this project using Google Colab. The main idea behind this project is to understand how machine learning can be used to predict car prices based on different features.

## About the Project

In this project, I used a Ford car dataset and performed some data analysis and preprocessing before training the model.

I used two machine learning algorithms:
- Linear Regression
- Random Forest Regression

After comparing both models, I found that Random Forest performed better on my test dataset.

## Tools and Libraries Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib

## Features Used for Prediction

- Car Model
- Transmission
- Mileage
- Fuel Type
- Tax
- MPG
- Engine Size
- Car Age

## Model Performance

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 1360.24 | 1924.12 | 0.836 |
| Random Forest | 886.66 | 1343.48 | 0.920 |

Random Forest gave around 92% R² score on the test dataset.

## Sample Prediction

I tested the model with a sample Ford Fiesta having the following details:

- Model: Fiesta
- Transmission: Manual
- Mileage: 25000
- Fuel Type: Petrol
- Engine Size: 1.0
- Car Age: 4 years

Predicted Price: **£9,194.18**

## Files in this Repository

- `ford_price (1).ipynb` - Google Colab notebook containing the project code.
- `ford (1).csv` - Dataset used for training and testing.

## How to Run

1. Open the notebook in Google Colab.
2. Upload the dataset or update the CSV file path.
3. Run all the cells one by one or use Run All.
4. The notebook will train the models and display the results.

## What I Learned

While working on this project, I learned about data preprocessing, one-hot encoding, feature scaling, model training, model evaluation and price prediction using machine learning.

There is still scope to improve the model by using more data and trying different algorithms.

## Author

Anup Mahadani

BCA Student
