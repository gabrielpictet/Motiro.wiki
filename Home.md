# Motiro (Moti) Data Processing Overview

Two raw files contain Motiro standard Motivational survey respondent data (aka "Moti"):
> * answers-staff.csv
> * answers-volunteers.csv

Both data files contain non-Latin scripts so they are first opened and saved in Notepad as a txt file in UTF-8 format. CSV Files are corrupted when opened in Excel as per default.

Run DataPrep.jpynb to create dataframes for analysis
DataPrep created three types of dataframes:
> * Individuals.csv or Individuals.txt where one row is one survey respondent
> * Teams.csv or Teams.txt where one row is a Team of respondents
> * Countries where one row is a country - i.e a National Society


![Moti data processing](https://github.com/user-attachments/assets/1d3a80c1-4dd6-479d-9e06-ea49fb727f84)
