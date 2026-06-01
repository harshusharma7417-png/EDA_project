# EDA_project
EDA project 

import pandas as pd

df = pd.read_csv(
    r"C:\Users\User\OneDrive\Desktop\Sample - Superstore.csv",
    encoding="latin1"
)

print(df.head())
print(df.shape)


print(df.info())

print(df.dtypes)

print(df.isnull().sum())

print(df.describe())

print("Duplicate Rows:", df.duplicated().sum())


for col in df.columns:
    print(f"{col}: {df[col].nunique()} unique values")

print("Duplicate Rows:", df.duplicated().sum())

sales_by_category = df.groupby("Category")["Sales"].sum()
print(sales_by_category)

print(df[["Sales", "Profit"]].corr())

import seaborn as sns
import matplotlib.pyplot as plt

sns.boxplot(x=df["Sales"])

plt.title("Sales Outlier Detection")

plt.savefig("sales_boxplot.png")
plt.show()


print("Mean:", df["Sales"].mean())
print("Median:", df["Sales"].median())
print("Std Dev:", df["Sales"].std())

print(df["Sales"].corr(df["Profit"]))

from scipy.stats import ttest_ind

tech = df[df["Category"]=="Technology"]["Profit"]
furniture = df[df["Category"]=="Furniture"]["Profit"]

t_stat, p_value = ttest_ind(tech, furniture)

print("P-value:", p_value)

