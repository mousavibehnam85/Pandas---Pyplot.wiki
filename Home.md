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

     #Grouping by region and calculating the mean
     region_means = happiness_data.groupby('Country or region')['Score'].mean()
     print(region_means)

<img width="694" alt="Screen Shot 2024-01-13 at 3 36 26 PM" src="https://github.com/mousavibehnam85/Pandas---Pyplot/assets/154640858/fc52feb8-7e35-420f-8e96-81a0e9a7e5b3">


     #creating a bar plot for creating score of average happiness for every region
     plt.figure(figsize=(15,6))
     region_means.plot(kind='bar')
     plt.title('Av HAP PER REG')
     plt.xlabel('Region')
     plt.ylabel('Score')
     plt.xticks(rotation=90, fontsize=6)
     plt.show()

<img width="1004" alt="Screen Shot 2024-01-13 at 3 38 08 PM" src="https://github.com/mousavibehnam85/Pandas---Pyplot/assets/154640858/59cc06d3-8601-4f97-97f9-fe610009f97b">

     plt.scatter(happiness_data['GDP per capita'], happiness_data['Score'])
     plt.title('GDP per capita Vs. H-Score')
     plt.xlabel('GDP per capita')
     plt.ylabel('Happiness Score')
     plt.show()

<img width="628" alt="Screen Shot 2024-01-13 at 3 40 04 PM" src="https://github.com/mousavibehnam85/Pandas---Pyplot/assets/154640858/ba96b8cd-1b4c-487f-bd69-7047a75a74d4">


