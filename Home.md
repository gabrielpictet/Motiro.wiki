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

# Data analysis

Moti survey data can be analyzed at three level: individual, team and country.

## Individual-level analysis

This is the most granular level, where one observation (one row in the dataframe) is an individual respondent
Code for individual analysis can be found in Individuals.jpynb which reads Individual.csv as input (see above)
Individuals.jpynb can be run cell-by cell to create the desired graphs

Correlation heatmaps between two variables - user is prompted to choose x and y variables
![image](https://github.com/user-attachments/assets/05494db0-c847-4c6f-9f66-a9e36ccd04aa)


## Team level analysis

## Country level analysis