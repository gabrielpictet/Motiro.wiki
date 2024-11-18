# Motiro (Moti) Data Processing

## Overview

Two csv files contain Motiro standard Motivational survey (aka "Moti") respondent answers:
> * answers-staff.csv
> * answers-volunteers.csv

Age and sex columns not included to preserve anonymity of data

Both data files contain non-Latin scripts so they are first opened and saved in Notepad as a txt file in UTF-8 format. CSV Files are corrupted when opened in Excel as per default.

Run DataPrep.jpynb to create dataframes for analysis

DataPrep.jpynb creates three dataframes:
> * Individuals.csv or Individuals.txt where one row is one survey respondent
> * Teams.csv or Teams.txt where one row is a Team of respondents
> * Countries where one row is a country - i.e a National Society

## Data preparation

![Moti data processing](https://github.com/user-attachments/assets/bc56051d-5209-43ff-aa45-ff3ae61dc824)
