# Motiro (Moti) Data Processing

## Overview

Two csv files contain Motiro standard Motivational survey (aka "Moti") respondent answers:
> * answers-staff.csv
> * answers-volunteers.csv

Age and sex columns are blank to preserve anonymity of data
Column names are the Moti survey questions e.g. "I feel I can be myself at work"
Answers are strings - they are the literal statements selected by the respondents, e.g. "fully agree"

Both data files contain non-Latin scripts so they are first opened and saved in Notepad as a txt file in UTF-8 format. CSV Files are corrupted when opened in Excel as per default.

Run DataPreparation.jpynb to create dataframes for analysis

DataPreparation.jpynb
* > replaces strings by integers, e.g. "_fully agrees_" becomes _5_
* > changes the column name to a one word variable
* > computes the scores for each individual
* > assigns countries (NS) and regions based on 'Team Name' via Team_Country_Region.py
* > computes mean and median scores for teams and countries

DataPreparation.jpynb creates three dataframes:
> * Individual.csv where one row is one survey respondent
> * Team.csv where one row is a Team of respondents
> * Country.csv where one row is a country - i.e a National Society

## Data preparation

![Moti data processing](https://github.com/user-attachments/assets/bc56051d-5209-43ff-aa45-ff3ae61dc824)
