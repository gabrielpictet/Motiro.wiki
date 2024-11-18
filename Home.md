Motiro (Moti) Data Overview

Two raw files contain Motiro standard Motivational survey respondent data (aka "Moti"):
answers-staff.csv
answers-volunteers.csv

Both data files contain non-Latin scripts so they are first opened and saved in notepad. Files are corrupted when opened in Excel as per default.
Run DataPrep.jpynb to create dataframes for analysis
DataPrep created three types of dataframes:
> * Individuals.csv or Individuals.txt where one row is one survey respondent
> * Teams.csv or Teams.txt where one row is a Team of respondents
> * Countries where one row is a country - i.e a National Society

Run ![Moti data processing]("C:\Users\gabriel.pictet\Documents\Gabriel\REAL\Moti\Moti data\Moti data processing.png")
