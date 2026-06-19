#  IPL Data Analysis (2008–2024)

## Overview
An end-to-end exploratory data analysis of 16 seasons of IPL cricket — 
1,095 matches and 260,000+ ball-by-ball records — uncovering insights 
across team performance, batting, bowling, venues, and the evolution 
of T20 cricket over time.

## Objective
To analyse historical IPL data and answer real cricket analytics 
questions — does winning the toss matter, which venues favour batting 
or chasing, how has scoring evolved, and who are the standout 
performers across match phases.

## Dataset
- Source: Kaggle — IPL Complete Dataset (2008–2024) by Prateek Bharadwaj
- matches.csv: 1,095 matches | 20 columns
- deliveries.csv: 260,920 ball-by-ball records | 17 columns

## Tech Stack
Python · Pandas · NumPy · Matplotlib · Seaborn

## Key Insights
- Toss winners won only ~50.8% of matches — toss has minimal real impact
- Chasing teams win more often than teams batting first
- Death overs (16–20) see the highest run rate and bowling economy
- Average first innings scores have risen significantly since 2008, 
  reflecting more aggressive modern T20 batting
- Virat Kohli is the all-time leading run scorer with 8014 runs
- YS Chahal is the all-time leading wicket taker with 205 wickets

## Project Structure
\```
IPL_Analysis/
├── data/
│   ├── matches.csv
│   └── deliveries.csv
├── notebooks/
│   └── IPL_EDA.ipynb
└── visuals/
    └── (24 saved chart images)
\```

## Analysis Sections
1. Match & Team Analysis — wins, toss impact, batting first vs chasing
2. Batting Analysis — top scorers, strike rates, phase-wise run rates
3. Bowling Analysis — wicket takers, economy, dismissal types
4. Venue Analysis — highest scoring grounds, chasing-friendly venues
5. Season Trends — evolution of scoring, competitiveness, POTM trends

## Author
Vivek 