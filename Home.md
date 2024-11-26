# Motiro (Moti) Data Processing

## Overview
The Moti dataset is produced by the Motiro app, currently in use in the Red Cross Red Crescent to measure volunteer and staff motivation, engagement and well-being.
The survey questionnaire and the graphical outputs on the app are based on self determination theory. The Moti dataset is therefore designed for the study of motivation among humanitarians, volunteers and employees alike.

The raw data set does not contain any identifying information and is therefore fully anonymous.

Raw data files can be obtained by writing to gabriel.pictet@ifrc.org

All Motiro datasets are available for Red Cross Red Crescent entities and our academic partners for research purposes

[Motiro](https://motiro.com/) is sponsored by the International Federation of Red Cross Red Crescent Societies (IFRC)

The Motiro app is supported by [Code Energy](https://code.energy/)


## Raw data files

Two csv files contain Motiro standard Motivational survey (aka "Moti") respondent answers:
> * answers-staff.csv
> * answers-volunteers.csv

Age and sex columns are blank to preserve anonymity of data

Column names are the Moti survey questions e.g. "I feel I can be myself at work"

Answers are strings - they are the literal statements selected by the respondents, e.g. "fully agree"

Both data files contain non-Latin scripts so they are first opened and saved in Notepad as a txt file in UTF-8 format. CSV Files are corrupted when opened in Excel as per default in Windows Explorer.

Raw files should have no invalid or missing values (except for sex and age)

## Prepare dataframes for analysis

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

### Data preparation

![Moti data processing](https://github.com/user-attachments/assets/18ee3759-a706-4748-a617-f26ac1a2280b)

# Data description
An overview of the dataset is provided by running DataDescription.jpynb

DataDescription.jpynb
> * reads Individual.csv
> * can be run cell-by cell to create the desired graphs
> * creates the following graphs

![Moti data description](https://github.com/user-attachments/assets/29fb9fa8-0476-450f-825d-63a99f8d5d0e)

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
Use Teams.jpynb to compare different teams and correlations at team level
Teams.jpynb
> * reads Team.csv
> * can be run cell-by cell to create the desired graphs
> * creates the following graphs (sample)

### Scatter plots - one bubble is one team
![image](https://github.com/user-attachments/assets/22acdc2f-1036-4d02-a17c-8bb201e10bde)
![image](https://github.com/user-attachments/assets/d2ad1629-270c-4892-a0d7-a19a0505923b)

### Combined scatter plots
![image](https://github.com/user-attachments/assets/70183c93-c08d-423b-987e-15f492d97abc)

### Box and whisker plots
![image](https://github.com/user-attachments/assets/2f853175-f5a4-4dec-880e-62f4d3bc2591)


## Country level analysis
The following notebooks create the graphs and tables for country reports:
> * Ukraine.jpynb
> * Lebanon.jpynb
> * Switzerland.jpynb
> * Honduras.jpynb
> * Mexico.jpynb
> * etc.

The country report notebooks
> * read Individual.csv
> * filter for the relevant country - 'Country'
> * allocate teams to circles e.g. regions, branches
> * drop invalid ballots based on user communication
> * creates a country dataframe, e.g. URC_ALL.csv for cleaned Ukraine data
> * creates relevant graphs and tabulations for country report in doc or slide format

Sample output

### Combined violin plot comparing country with others - for pasting in A4 layout format
![image](https://github.com/user-attachments/assets/daf05abd-83b0-4193-9d1f-9d2b4db9930b)

### Combined violin plot comparing country with others - for pasting in slide
![image](https://github.com/user-attachments/assets/5e8a40c1-2f9b-4f53-bfbd-c7ba72341cca)

### Comparisons between circles
![image](https://github.com/user-attachments/assets/4ceb56fa-37f5-4150-a624-3b27a8aa753c)

### Country-specific heatmaps
![image](https://github.com/user-attachments/assets/6ec5498d-3c1a-43dc-a715-f44f4282867b)
![image](https://github.com/user-attachments/assets/bf8dd6b0-81c2-4b33-bfa6-726a3a6d43e6)

### Country-specific correlations
![image](https://github.com/user-attachments/assets/502ddf75-3fa3-4491-afcd-98341592cfae)
![image](https://github.com/user-attachments/assets/03c49dfb-c651-468c-9d30-0bd4dd97e223)
![image](https://github.com/user-attachments/assets/c8b8e145-dbfc-45e9-96c2-db112c176906)

### Country-specific correlation and odds ratio matrix
![image](https://github.com/user-attachments/assets/ff6ae804-6ab2-42cf-bd7c-492b15832661)
![image](https://github.com/user-attachments/assets/26757e0b-b730-483d-b2e2-cb2ed1a2934b)

## Country, circle or team correlation network graphs based on SDT
![image](https://github.com/user-attachments/assets/529bb8ca-8aa9-4ea2-9fcf-0fb2ac207f80)




