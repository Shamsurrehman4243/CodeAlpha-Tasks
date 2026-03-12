# Car Price Prediction using Machine Learning

## Project Overview
This project builds a Machine Learning model to predict the selling price of a car using different features such as car age, present price, kilometers driven, fuel type, transmission, and ownership history.

The purpose of this project is to understand how machine learning can be applied to real-world price prediction problems in the automobile industry.

---

## Dataset
The dataset contains **301 car records** with the following features:

- Car_Name  
- Year  
- Selling_Price (Target Variable)  
- Present_Price  
- Driven_kms  
- Fuel_Type  
- Selling_type  
- Transmission  
- Owner  

---

## Technologies Used
This project uses the following tools and libraries:

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- Jupyter Notebook  

---

## Machine Learning Workflow

1. Load the dataset using Pandas  
2. Explore and analyze the dataset  
3. Perform data preprocessing  
4. Create new feature **Car_Age** from Year  
5. Encode categorical variables using `pd.get_dummies()`  
6. Split dataset into training and testing data  
7. Train a **Linear Regression model**  
8. Evaluate the model using **MAE, MSE, and R² score**  
9. Save the trained model using **pickle**

---

## How to Run the Project

### 1️⃣ Install required libraries
pip install pandas numpy matplotlib seaborn scikit-learn


### 2️⃣ Open Jupyter Notebook
jupyter notebook


### 3️⃣ Open the project notebook
Car_Price_Prediction.ipynb


### 4️⃣ Run all cells
Press: Shift + Enter


The notebook will:
- Load the dataset  
- Train the model  
- Evaluate performance  
- Save the trained model  

---

## Model Output

The trained model predicts car selling prices based on input features.

The final trained model is saved as: models/car_price_model.pkl


---

## Author

**Shams Ur Rehman** 
