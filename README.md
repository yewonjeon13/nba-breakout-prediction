
# Beyond the Box Score: NBA Breakout Player Prediction

### Predictive Analytics | Machine Learning | NBA Player Development

An independent sports analytics project that uses historical NBA player performance and machine learning to identify potential breakout players for the 2026–27 NBA season, with a dedicated Utah Jazz scouting case study.

**Author:** Yewon Jeon  
**Tools:** Python, pandas, NumPy, scikit-learn, Jupyter Notebook, Tableau

---

## 1. Project Overview

Identifying emerging talent before a major improvement in performance can help NBA teams prioritize scouting, player development, and roster evaluation.

This project investigates whether historical player statistics, advanced performance metrics, and development trends can be used to estimate the likelihood of a player experiencing a breakout season.

### Research Questions

- Can historical NBA player performance predict next-season breakouts?
- Do advanced player metrics improve predictive performance compared to traditional statistics?
- Which players are the strongest breakout candidates for the 2026–27 season?
- How can predictive analytics support player development and scouting decisions for the Utah Jazz?

---

## 2. Key Findings

| Metric | Result |
|---|---:|
| Prediction Season | 2026–27 |
| Eligible Players | 175 |
| NBA Teams | 30 |
| Average Breakout Probability | 19.17% |
| Expected Breakout Players | 33.55 |
| Selected Model | Logistic Regression |
| Holdout ROC-AUC | 0.732 |
| Holdout Average Precision | 0.519 |

The advanced-feature Logistic Regression model achieved the highest mean average precision among the evaluated model configurations during cross-validation.

The results suggest that the model is more appropriate for ranking potential breakout candidates than making definitive binary predictions.

---

## 3. Interactive Tableau Dashboard

[View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/yewon.jeon6883/viz/BeyondtheBoxScoreNBABreakoutPlayerPrediction/01_LeagueOverview)

The dashboard translates machine learning outputs into three interactive analytical views designed for league-wide analysis, team-specific scouting, and model evaluation.

### League Overview

- League-wide breakout candidate rankings
- Predicted probability distribution
- Team-level breakout potential
- Expected number of breakout players by team

![League Overview](dashboard/images/01_League_Overview.png)

### Utah Jazz Scouting

- Individual player breakout probabilities
- Playing opportunity versus breakout potential
- Scouting priorities and monitoring tiers
- Player-specific development recommendations

![Utah Jazz Scouting](dashboard/images/02_Utah_Jazz_Scouting.png)

### Model Performance & Validation

- Holdout model evaluation
- Cross-validation model comparison
- Model strengths and limitations
- Recommended applications of predictive results

![Model Performance](dashboard/images/03_Model_Performance.png)

---

## 4. Data & Methodology

### Data Collection

The project uses historical NBA player-season statistics covering the 2014–15 through 2025–26 seasons.

The dataset incorporates traditional and advanced player performance metrics, including:

- Age and playing experience
- Games played and minutes
- Scoring and offensive production
- Shooting efficiency
- Usage rate
- Advanced player impact metrics
- Historical performance trends

### Data Preparation

The data preparation process includes:

- Collecting historical player-season statistics
- Cleaning and consolidating traditional and advanced datasets
- Handling missing values
- Applying player eligibility criteria
- Engineering predictive features
- Constructing a next-season breakout target
- Preparing model outputs for Tableau visualization

### Exploratory Data Analysis

Exploratory analysis examines relationships between player development and factors such as age, playing time, scoring efficiency, offensive involvement, and historical performance.

The analysis also explores player-level development patterns and feature relationships to support model development.

---

## 5. Machine Learning

### Problem Formulation

The prediction task is formulated as a binary classification problem at the player-season level.

The objective is to estimate the probability that an eligible NBA player will experience a breakout in the following season.

### Model Selection

Three classification algorithms were evaluated using traditional and advanced feature sets:

- Logistic Regression
- Random Forest
- Decision Tree

Historical temporal validation was used to evaluate model performance while respecting the chronological structure of player-season data.

### Cross-Validation Results

| Model | Feature Set | Mean AP | Mean ROC-AUC |
|---|---|---:|---:|
| Logistic Regression | Advanced | 0.4111 | 0.7228 |
| Random Forest | Advanced | 0.3570 | 0.6653 |
| Logistic Regression | Traditional | 0.3527 | 0.6650 |
| Random Forest | Traditional | 0.3378 | 0.6563 |
| Decision Tree | Advanced | 0.2866 | 0.6149 |
| Decision Tree | Traditional | 0.2668 | 0.6398 |

Logistic Regression with advanced features was selected as the final model based on its cross-validation performance.

---

## 6. Holdout Model Performance

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 0.787 |
| ROC-AUC | 0.732 |
| Average Precision | 0.519 |
| Precision | 0.667 |
| Recall | 0.067 |
| F1 Score | 0.121 |

The holdout ROC-AUC of 0.732 indicates that the model has useful discriminatory ability when ranking potential breakout candidates.

Although precision reached 66.7%, recall remained low at 6.7% at the evaluated classification threshold. This indicates that the model identifies a relatively small subset of actual breakout players while missing many others.

Therefore, predicted probabilities should be interpreted as scouting prioritization scores rather than definitive player classifications.

---

## 7. Utah Jazz Scouting Case Study

The league-wide prediction framework was applied to the Utah Jazz to demonstrate how machine learning can support team-specific player development and scouting decisions.

### Team Overview

| Metric | Utah Jazz |
|---|---:|
| Eligible Players | 7 |
| Average Breakout Probability | 21.83% |
| Expected Breakout Players | 1.53 |
| Top Breakout Candidate | Cody Williams |

### Player Rankings

| Rank | Player | Breakout Probability |
|---:|---|---:|
| 1 | Cody Williams | 45.87% |
| 2 | Vince Williams Jr. | 35.70% |
| 3 | Ace Bailey | 29.14% |
| 4 | Isaiah Collier | 19.93% |
| 5 | Kyle Filipowski | 9.67% |
| 6 | Keyonte George | 7.37% |
| 7 | Brice Sensabaugh | 5.11% |

### Scouting Applications

The Utah Jazz case study demonstrates how predictive analytics can support:

- Prioritizing players for additional film review
- Identifying potential development opportunities
- Evaluating playing time and offensive involvement
- Establishing player monitoring priorities
- Tracking relevant performance metrics throughout the season

The recommendations are intended to complement qualitative scouting, coaching assessments, and basketball expertise rather than replace them.

---

## 8. Limitations & Future Improvements

### Limitations

- Historical player statistics cannot fully capture injuries, coaching changes, roster changes, or individual development circumstances.
- Breakout predictions depend on the operational definition of a breakout season.
- Low recall limits the model's effectiveness as a standalone classification tool.
- Predicted probabilities may not be perfectly calibrated.
- Historical model performance does not guarantee future predictive accuracy.

### Future Improvements

- Incorporate injury history and player availability.
- Include lineup, tracking, and team-context data.
- Explore additional classification algorithms.
- Optimize classification thresholds for scouting objectives.
- Evaluate probability calibration.
- Validate predictions against actual 2026–27 season outcomes.

---

## 9. Repository Structure

    nba-breakout-prediction/
    ├── dashboard/
    │   ├── data/
    │   └── images/
    ├── data/
    │   ├── raw/
    │   └── processed/
    ├── models/
    ├── notebooks/
    │   ├── 01_data_collection.ipynb
    │   ├── 02_data_cleaning.ipynb
    │   ├── 03_exploratory_data_analysis.ipynb
    │   ├── 04_machine_learning.ipynb
    │   └── 05_dashboard_preparation.ipynb
    ├── reports/
    │   └── figures/
    ├── src/
    ├── .gitignore
    ├── requirements.txt
    └── README.md

---

## 10. Getting Started

### Install Dependencies

    pip install -r requirements.txt

### Run the Analysis

Open the project in Jupyter Notebook or Visual Studio Code and execute the notebooks in numerical order.

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis
4. Machine Learning
5. Dashboard Preparation

The dashboard preparation notebook generates analytical datasets for Tableau visualization.

---

## 11. Technical Skills Demonstrated

| Area | Skills |
|---|---|
| Data Collection | Historical sports data collection |
| Data Engineering | Data cleaning, transformation, integration |
| Data Analysis | Exploratory analysis, statistical interpretation |
| Machine Learning | Binary classification, feature engineering, model selection |
| Model Evaluation | Temporal validation, holdout testing, performance metrics |
| Data Visualization | Tableau, interactive dashboards, visual storytelling |
| Business Intelligence | KPI development, decision support, analytical recommendations |

---

## 12. Author

**Yewon Jeon**

Information Systems Student  
David Eccles School of Business  
University of Utah

Interests: Data Analytics, Business Intelligence, Machine Learning, and Sports Analytics.

---

### Project Highlights

- Analyzed 12 NBA seasons (2014–15 to 2025–26)
- Evaluated 175 eligible players across 30 NBA teams
- Applied machine learning to predict breakout potential
- Developed a Utah Jazz scouting case study
- Built three interactive Tableau dashboard views

---

## Disclaimer

This project is an independent research and portfolio project for educational and analytical purposes. It is not affiliated with, endorsed by, or sponsored by the NBA or the Utah Jazz.

Predicted probabilities and scouting recommendations are analytical estimates and should not be interpreted as guaranteed outcomes or official player evaluations.
