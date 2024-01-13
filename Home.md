Welcome to the Pandas---Pyplot wiki!

# Data is read from a *.csv file, then a simple analysis is done using Pandas and Pyplot.....


     #####Basic Data Analysis with Python
     #
     # First !pip install pandas and libraries are needed pandas for data maniuplation and matplotlib for visualization of the data
     import pandas as pd
     import matplotlib.pyplot as plt

     # I downloded the data from kaggle about the population happiness
     happiness_data = pd.read_csv('/Users/behnam/Downloads/2019.csv')

     #display the first few rows of the dataset
     print(happiness_data.head())

<img width="604" alt="Screen Shot 2024-01-13 at 3 30 17 PM" src="https://github.com/mousavibehnam85/Pandas---Pyplot/assets/154640858/13f5c7ba-a33b-4199-a507-e52eb27579fd">

     #display basic info
     print(happiness_data.info())

<img width="454" alt="Screen Shot 2024-01-13 at 3 31 31 PM" src="https://github.com/mousavibehnam85/Pandas---Pyplot/assets/154640858/c843c8da-c8c1-424f-9aef-ed3217f765df">

     #check for missing data in each column or drop or forward fill the missing value
     # Example: happiness_data.dropna(inplace=True)
     # or
     # happiness_data.fillna(method='ffill', inplace=True)
     print(happiness_data.isnull().sum())

<img width="437" alt="Screen Shot 2024-01-13 at 3 33 14 PM" src="https://github.com/mousavibehnam85/Pandas---Pyplot/assets/154640858/f64723c4-fcca-4c47-9b27-b26b74575d70">

     #for statical data like mean, percentiles
     print(happiness_data.describe())

<img width="545" alt="Screen Shot 2024-01-13 at 3 34 22 PM" src="https://github.com/mousavibehnam85/Pandas---Pyplot/assets/154640858/bb473135-c5bb-4674-8cd7-997a11722f35">

