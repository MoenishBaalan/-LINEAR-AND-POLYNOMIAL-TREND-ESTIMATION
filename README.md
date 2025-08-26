# LINEAR AND POLYNOMIAL TREND ESTIMATION
Date: 
### AIM:
To Implement Linear and Polynomial Trend Estiamtion Using Python.

### ALGORITHM:
Import necessary libraries (NumPy, Matplotlib)

Load the dataset

Calculate the linear trend values using least square method

Calculate the polynomial trend values using least square method

End the program
### PROGRAM:
A - LINEAR TREND ESTIMATION
```
MOENISH BAALAN G
212223220057
```
```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression
from sklearn.preprocessing import PolynomialFeatures

df = pd.read_csv("results.csv")
df['date'] = pd.to_datetime(df['date'])
yearly_scores = df.groupby(df['date'].dt.year)['home_score'].mean().reset_index()
yearly_scores.rename(columns={'date': 'year', 'home_score': 'avg_home_score'}, inplace=True)
yearly_scores = yearly_scores[yearly_scores['year'] >= yearly_scores['year'].max() - 50]

X = yearly_scores["year"].values.reshape(-1, 1)
y = yearly_scores["avg_home_score"].values
X_norm = X - X.min()

linear_model = LinearRegression()
linear_model.fit(X_norm, y)
y_pred_linear = linear_model.predict(X_norm)

poly = PolynomialFeatures(degree=3)
X_poly = poly.fit_transform(X_norm)
poly_model = LinearRegression()
poly_model.fit(X_poly, y)

X_range = np.linspace(X_norm.min(), X_norm.max(), 300).reshape(-1, 1)
X_range_poly = poly.transform(X_range)
y_pred_poly_smooth = poly_model.predict(X_range_poly)

plt.figure(figsize=(10,5))
plt.scatter(X, y, color="blue", label="Actual Data")
plt.plot(X, y_pred_linear, color="red", label="Linear Trend")
plt.title("Average Home Score Trend by Year (Linear Regression)")
plt.xlabel("Year")
plt.ylabel("Average Home Score")
plt.legend()
plt.grid(True)
plt.show()

plt.figure(figsize=(10,5))
plt.scatter(X, y, color="blue", label="Actual Data")
plt.plot(X_range + X.min(), y_pred_poly_smooth, color="green", linestyle="--", label="Polynomial Trend (degree=3)")
plt.title("Average Home Score Trend by Year (Polynomial Regression - Curved)")
plt.xlabel("Year")
plt.ylabel("Average Home Score")
plt.legend()
plt.grid(True)
plt.show()


```
### OUTPUT
A - LINEAR TREND ESTIMATION:

<img width="1111" height="581" alt="image" src="https://github.com/user-attachments/assets/9750c402-8b93-4361-9e69-57d47024126b" />


B- POLYNOMIAL TREND ESTIMATION:

<img width="1115" height="608" alt="image" src="https://github.com/user-attachments/assets/3255cbab-e997-4998-9560-0c354160ec5e" />


### RESULT:
Thus the python program for linear and Polynomial Trend Estiamtion has been executed successfully.
