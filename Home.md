# Motiro (Moti) Data Processing

## Overview

### Raw data files

Two csv files contain Motiro standard Motivational survey (aka "Moti") respondent answers:
> * answers-staff.csv
> * answers-volunteers.csv

Age and sex columns are blank to preserve anonymity of data

Column names are the Moti survey questions e.g. "I feel I can be myself at work"

Answers are strings - they are the literal statements selected by the respondents, e.g. "fully agree"

Both data files contain non-Latin scripts so they are first opened and saved in Notepad as a txt file in UTF-8 format. CSV Files are corrupted when opened in Excel as per default in Windows Explorer.

Raw files should have no invalid or missing values (except for sex and age)

### Prepare dataframes for analysis

Run DataPreparation.jpynb to create dataframes for analysis

DataPreparation.jpynb
> * replaces strings by integers, e.g. "_fully agrees_" becomes _5_
> * changes the column name to a one word variable
> * computes the scores for each individual
> * assigns countries (NS) and regions based on 'Team Name' via Team_Country_Region.py
> * computes mean and median scores for teams and countries

DataPreparation.jpynb creates three dataframes:
> * Individual.csv where one row is one survey respondent
> * Team.csv where one row is a Team of respondents
> * Country.csv where one row is a country - i.e a National Society

## Data preparation

![Moti data processing](https://github.com/user-attachments/assets/18ee3759-a706-4748-a617-f26ac1a2280b)

# Data description
An overview of the most current dataset is provided by running DataDescription.jpynb
DataDescription.jpynb
> * reads individual.csv
> * can be run cell-by cell to create the desired graphs
> * creates the following graphs (sample)

## Distribution of respondents by position and country

![image](https://github.com/user-attachments/assets/ac87c630-067b-4062-9278-9f6e953356f1)

## Distribution of respondents by position and IFRC Region
![image](https://github.com/user-attachments/assets/14d2d2ef-ed09-47b4-83e6-10dad7d08175)


# Data analysis

Moti survey data can be analyzed at three level: individual, team and country.

## Individual-level analysis

This is the most granular level, where one observation (one row in the dataframe) is an individual respondent.
Code for individual analysis can be found in Individuals.jpynb which reads Individual.csv as input (see above)
Individuals.jpynb can be run cell-by cell to create the desired graphs

### Heatmaps between two variables - user is prompted to choose x and y variables
![image](https://github.com/user-attachments/assets/05494db0-c847-4c6f-9f66-a9e36ccd04aa)

### Combined heatmaps comparing staff and volunteers
![image](https://github.com/user-attachments/assets/6be95489-46a8-4183-a494-f7eb94c51976)

### Combined heatmaps between four variables
![image](https://github.com/user-attachments/assets/e5e4fb67-5511-4f2d-b315-a2786b42f913)

### Correlation matrix with all variables
![image](https://github.com/user-attachments/assets/bbfcd381-5ac2-47eb-b70d-f03144504f6b)

### Correlation matrix with selected variables
![image](https://github.com/user-attachments/assets/8dbe36a8-dfd3-4ed8-bc4a-d169e8d1dadd)

### Box and whisker plots to compare country scores - select countries to be compared
![image](https://github.com/user-attachments/assets/131b1e68-4f1c-444e-aa4e-2d616baab470)

### Box and whisker plots to compare staff and volunteer scores - select countries to include in graph
![image](https://github.com/user-attachments/assets/dad49450-e55b-44b9-b665-c0437493e50e)

## Combined box and whisker plots for key variables - select countries to include in graph
![image](https://github.com/user-attachments/assets/90ea6728-77b0-4914-8ca5-46f9d43a17a6)

## Combined violin plots for key variables - select countries to include in graph
![image](https://github.com/user-attachments/assets/ca57bff7-8381-4cd2-9c03-f16c2c163a46)

## Joint correlation plots
![image](https://github.com/user-attachments/assets/959bc5e8-b012-4cee-bf3f-c420a2bb2ef7)
![image](https://github.com/user-attachments/assets/05ccb289-55c2-4656-893e-6a8b1ea73049)
![image](https://github.com/user-attachments/assets/e80f0205-b638-45e7-b2b5-b34b0947a75a)

## Density plots
![image](https://github.com/user-attachments/assets/4f9e3b57-2459-4620-a8c0-f3c43dac04a9)
![image](https://github.com/user-attachments/assets/d9b9f448-a7ab-4fd0-b2bb-ba13802f3eda)

## Team comparisons on selected variables
![image](https://github.com/user-attachments/assets/480ad884-82e4-40bf-8c48-abf7e2bc5ad1)


## Team level analysis

## Country level analysis