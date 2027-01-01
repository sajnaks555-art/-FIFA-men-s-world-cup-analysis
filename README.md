
# ⚽ FIFA Men's World Cup Analysis

## 📌 Project Overview

This project focuses on analyzing historical FIFA Men's World Cup data from 1930 to 2022 to uncover insights into match statistics, goal-scoring trends, team performance, host nation advantages, and tournament outcomes.

The project uses **Python for data cleaning, exploratory data analysis (EDA), and statistical analysis**, along with **Microsoft Power BI** to create an interactive dashboard for visualizing key findings.

## 🎯 Project Objectives

- Analyze historical FIFA Men's World Cup match data.
- Identify goal-scoring trends across different tournaments and decades.
- Evaluate team performance based on wins, losses, draws, and win rates.
- Compare host nations' performance with other participating teams.
- Analyze knockout-stage matches, extra time, and penalty shootouts.
- Identify the highest and lowest goal-scoring tournaments.
- Present key insights through an interactive Power BI dashboard.

## 📂 Dataset

The project uses two datasets:

- `matches.csv` – Contains match-level information, including teams, scores, match dates, tournament stages, and match results.
- `tournaments.csv` – Contains tournament information, including year, host country, winner, and number of participating teams.

**Data Source:** [FIFA World Cup Dataset – GitHub](https://github.com/jfjelstul/worldcup)

## 🛠️ Tools & Technologies

- **Python** – Data analysis and preprocessing
- **Pandas** – Data manipulation and cleaning
- **Seaborn** – Statistical data visualization
- **Matplotlib** – Data visualization
- **Plotly Express** – Interactive visualizations
- **Google Colab** – Python development environment
- **Microsoft Power BI** – Interactive dashboard development

## 🔍 Project Workflow

### 1. Data Collection
- Imported match and tournament datasets using Pandas.
- Loaded CSV files directly from the GitHub dataset repository.

### 2. Data Cleaning & Preprocessing
- Filtered the datasets to include only men's FIFA World Cup tournaments.
- Converted match dates into datetime format.
- Merged match and tournament datasets using `tournament_id`.
- Created additional features:
  - Total Goals
  - Goal Difference
  - Decade
  - Match Stage Type (Group / Knockout)
- Standardized historical team names, including West Germany to Germany.
- Checked for missing values and duplicate match records.

### 3. Exploratory Data Analysis (EDA)

Performed analysis to explore different aspects of World Cup history:

- Average goals per match by year.
- Average goals per match by decade.
- Top 10 teams by win rate (minimum 20 matches).
- Host nations versus other teams' win rates.
- Knockout matches, extra-time matches, and penalty shootouts.
- Highest goal-difference matches.
- Group-stage versus knockout-stage goal averages.
- Tournament winners and title distribution.

### 4. Data Visualization

Created visualizations using Matplotlib, Seaborn, and Plotly to identify patterns and trends in historical tournament data.

Also generated an interactive goal-scoring trend visualization using Plotly.

### 5. Power BI Dashboard

Developed an interactive dashboard featuring:

- Total Matches
- Total Goals
- Average Goals per Match
- Host Wins
- Penalty Percentage
- Average Goals per Match by Year
- Win Rate by Team
- Interactive Year Slicer

## 📊 Key Insights

The Power BI dashboard displays the following metrics:

| Metric | Value |
|---|---:|
| Total Matches | 889 |
| Total Goals | 2,408 |
| Average Goals per Match | 2.71 |
| Host Wins | 4 |
| Penalty Percentage | 16.83% |

The dashboard also provides a comparison of team win rates and historical goal-scoring trends.

*Note: These figures represent the metrics displayed in the Power BI dashboard.*

## 📁 Project Files

The Python analysis exports the following processed datasets:

- `wc_matches_clean.csv` – Cleaned match-level dataset.
- `wc_team_stats.csv` – Aggregated team performance statistics.
- `wc_tournaments.csv` – Tournament-level dataset.

The notebook also generates visualizations and an interactive HTML chart.

## 🚀 Project Outcome

Successfully developed an end-to-end sports data analytics project combining Python-based data analysis with Power BI dashboard development.

This project provided practical experience in data preprocessing, feature engineering, exploratory data analysis, statistical comparisons, and interactive data visualization.

## 📚 Skills Gained

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Manipulation using Pandas
- Statistical Analysis
- Data Visualization
- Interactive Dashboard Development
- Sports Analytics

---

**Project Domain:** Sports Analytics | Data Analytics

**Author:** Sajna KS
