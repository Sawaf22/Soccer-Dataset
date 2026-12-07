# Soccer Dataset Analysis ⚽

## Introduction

In this project, I worked with a soccer dataset containing information about matches played in different European leagues and seasons.

The main purpose of this analysis is to explore match results and team performance, and try to answer two questions:

1. Which team has won the most matches?
2. Does playing at home give a team a better chance of winning?

## Dataset

The dataset contains information about soccer matches, including:

- Country and league.
- Match date and season.
- Home and away teams.
- Goals scored by both teams.

The analysis mainly focuses on the match information stored in `Match.csv`.

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Wrangling

I started by loading the dataset and exploring its structure using `info()`, `describe()`, and other Pandas functions.

I also checked for missing values and duplicated records.

Since the analysis focuses on match results, I removed columns related to player positions, player IDs, and match events such as cards, corners, and possession.

This left me with the columns needed for the analysis.

## Exploratory Data Analysis

### 1. Which team won the most matches?

To answer this question, I created a new column called `winner` based on the goals scored by each team.

- If the home team scored more goals, it was considered the winner.
- If the away team scored more goals, it was considered the winner.
- If both teams scored the same number of goals, the result was a draw.

After that, I counted the number of wins for each team and used a bar chart to compare them.

**Result:**

FC Barcelona had the highest number of wins, with 234 victories.

AC Arles-Avignon had the lowest number among the teams highlighted in the analysis, with only 3 victories.

### 2. Does playing at home affect the chance of winning?

For this question, I created a new column called `win_category` to classify match results:

- `1`: Home team won.
- `0`: Away team won.
- `2`: Draw.

I used histograms and scatter plots to explore the relationship between home and away goals and compare match results.

I also calculated the percentage of matches won by the home team and the percentage of matches where the home team did not win.

**Observation:**

The visualizations showed differences between home and away team performance. However, the results were not enough to make a clear conclusion about the effect of playing at home.

## Conclusion

From this analysis, I found that FC Barcelona had the highest number of wins in the dataset, with 234 victories.

For the second question, the analysis explored home and away team performance using goals and match results. However, further analysis would be needed to reach a reliable conclusion about home advantage.

## Future Work

Some ideas that could make this analysis better:

- Compare team performance across different seasons.
- Analyze the number of goals scored by each team over time.
- Compare home and away win percentages separately, excluding draws.
- Investigate which leagues have the highest scoring matches.

---

**Author:** [Sawaf22](https://github.com/Sawaf22)
