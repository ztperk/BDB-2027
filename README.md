# BDB-2027
Big Data Bowl 2027: The Break Point: Combine to the NFL

# Project Overview 
This year's Kaggle Big Data Bowl competition challenges teams to identify key analytical insights from NFL tracking data to uncover patterns and relationships that may not have been obvious through traditional analysis. Our project focuses specifically on wide receivers and their NFL Combine performance.

Do the drills prospects perform at the Combine actually translate to in-game production? To investigate this, we examine how combine athletic measurements relate to a wide receiver's ability to accelerate out of cuts, create separation, and achieve success at the NFL level. In hopes to identify key busts or underdogs in the draft. 

# Research Questions
Our project explores the relationship between combine performance and in-game tracking data for all Wide Receivers to answer the following research questions:
- How do the combine drills translate to acceleration at the exit of the cut?
- How do their combined acceleration translate to NFL success? 
- Does the direction of the cut matter for certain wide receivers? 
- Which drills best translate to in game action and how can we determine which WR will break out in the league? 
- Can we create a predictive score that highlights which WR will be a standout or bust

# Data Sources:
- players.csv
- combine_tracking.csv
- combine_results.csv
- games.csv
- game_tracking_2023.csv
- game_tracking_2024.csv
- game_tracking_2025.csv
- player_play.csv
- player_sucess.csv

# Methodology 
- Data cleaning and preprocessing
- Wide Receivers identification and filtering
- Acceleration, speed, and change of direction analysis
- Models

# Repository Structure 

```text
BDB-2027/
│
├── data/
│   ├── players.csv
│   ├── combine_tracking.csv
│   ├── combine_results.csv
│   ├── games.csv
│   ├── game_tracking_2023.csv
│   ├── game_tracking_2024.csv
│   ├── game_tracking_2025.csv
│   ├── player_play.csv
│   └── player_sucess.csv
│
├── notebooks/
├── scripts/
├── figures/
└── README.md
```

# Contributors: 
Zach Perkins, Daniel Vazquez, Jordyn Woodling 

# Python Libraries: 
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Statsmodels




