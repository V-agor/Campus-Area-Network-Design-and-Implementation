🚦 City Traffic and Accident Analysis

📌 Project Overview

This project analyzes traffic accident data from the US Accidents (March 2023) dataset.
The objectives are:


Data Exploration – Understand the dataset, handle missing values, and identify key patterns.


Machine Learning Application – Apply a predictive model to explore accident severity and contributing factors.


⚠️ Note: This dataset does not contain information for New York.


🛠️ Step 1: Data Preparation & Cleaning


Before analysis, the dataset must be cleaned and explored.


Import libraries and load data
import pandas as pd


# Load dataset with low_memory disabled
data = pd.read_csv("US_Accidents_March23.csv", low_memory=False)
data.head()


Dataset Overview


Shape: 280,557 rows × 46 columns


Columns include: Accident ID, Source, Severity, Start/End time, Location (lat/lng), Distance, Weather conditions, Traffic features, etc.


