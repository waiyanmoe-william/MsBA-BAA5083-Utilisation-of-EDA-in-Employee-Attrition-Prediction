# Utilisation of EDA in Employee Attrition Prediction for Talent Retention Strategies

![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Dataset: IBM HR Analytics](https://img.shields.io/badge/Dataset-IBM%20HR%20Analytics-2D72B8?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-brightgreen?style=for-the-badge)

Employee attrition can cost organisations upward of 33% of a departing worker's annual salary. This project uses the [IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) dataset (1,470 records, 35 variables) and Tableau to explore what drives employees to leave, with visual exploratory data analysis as the primary method.

Completed as a group project for the Advanced Business Analytics and Visualisation module (BAA5083) during my Master of Business Analytics at Sunway University.

[![View on Tableau Public](https://img.shields.io/badge/View%20Dashboard-Tableau%20Public-E97627?style=for-the-badge&logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/wai.yan.moe7669/viz/BAA5083-IBMAttritionEDA/Story)

---

## Research Questions

This analysis set out to answer four questions:

1. Which demographic, role-related, and attitudinal variables are most strongly associated with attrition in this dataset?
2. What patterns, correlations, and interactions can visual EDA in Tableau uncover that might predict attrition?
3. Can EDA surface non-obvious drivers of attrition that traditional HR approaches tend to overlook?
4. How can the findings be translated into practical retention strategies?

---

## The Data Story

The analysis is structured as a nine-part narrative. Presenting the findings as a connected story rather than isolated charts makes it easier for decision-makers to follow the logic and see how different factors interact.

### 1. The Attrition Challenge: Overview & Key Roles

![Attrition overview dashboard with KPI cards, role treemap, and department headcount](<screenshots/1-The Attrition Challenge_Overview & Key Roles.png>)

The dashboard opens with three KPI cards across the top: 1,470 total employees, 237 departures, and a 16.12% overall attrition rate. On the left, the treemap sizes each job role by headcount and colours it by attrition rate. Sales Representatives stand out immediately at 39.76%, followed by Laboratory Technicians at 23.94% and Human Resources at 23.08%. Roles like Manager (4.90%) and Research Director (2.50%) sit at the opposite end. The bar chart on the right puts the department breakdown into context. Research & Development is by far the largest group at 961 employees, with Sales at 446 and HR at just 63.

### 2. Unpacking Key Drivers: Work Demands & Age

![Stacked bar charts showing attrition by overtime, business travel, and age group](<screenshots/2-Unpacking Key Drivers_Work Demands & Age.png>)

The stacked bars on the left separate employees by overtime status, and the split is hard to miss. Overtime workers leave at 30.53%, roughly three times the rate of those without (10.44%). Business travel, shown just below, follows the same pattern: frequent travellers at 24.91%, non-travellers at 8%. On the right, the age group bars trace a steep decline. The youngest bracket (18-20) reaches 57.14% attrition, and each subsequent group drops lower. By the mid-30s, the rate falls below 13%.

### 3. Demographics & Tenure: Profiling Risk (Part 1)

![Age distribution histogram, distance from home box plot, and tenure line chart](<screenshots/3-Demographics & Tenure_Profiling Risk (Part 1).png>)

Four charts share this dashboard. The histogram in the top right confirms the workforce skews towards the early 30s, with the average age at 36.92. The stacked bars in the top left repeat the age-attrition gradient from the previous story point, keeping the thread visible. The most revealing chart here is the tenure line in the bottom right. Attrition risk peaks at around 35% in the first year and then drops sharply, falling below 12% after seven or eight years. A slight uptick appears beyond 20 years, though the sample thins out at that point and the numbers become less reliable. The box plot on the bottom left compares commute distance for leavers and stayers. The medians sit almost on top of each other (around 7 miles), with heavy overlap between the two groups. Distance from home, at least in this dataset, does not meaningfully separate the two populations.

### 4. Demographics & Tenure: Profiling Risk (Part 2)

![Marital status attrition by gender and job level attrition chart](<screenshots/4-Demographics & Tenure_Profiling Risk (Part 2).png>)

The left side breaks attrition down by marital status and gender across two sets of stacked bars. Single employees stand out in both: 26.94% for males, 23.62% for females. Married and divorced employees hover between 7% and 13%, regardless of gender. On the right, the line chart tracks both headcount (blue) and attrition count (orange) across job levels. Level 1 dominates with 400 employees and 143 departures. The two lines diverge rapidly after that. By Level 5, there are 64 employees and only 5 departures.

### 5. Compensation Insights: Income & Attrition

![Monthly income distribution and box plots comparing income by role and attrition status](<screenshots/5-Compensation Insights_Income & Attrition.png>)

The box plot on the left gives the overall income picture: an average of $6,503 but a median of $4,919, pulled upward by outliers near $20,000. The main chart on the right is where the real insight sits. It shows box plots of monthly income for employees who left, broken down by department and then by role. Within Lab Technicians, Research Scientists, Sales Executives, and Healthcare Representatives, those who left earned visibly less than those who stayed. The pattern repeats across departments. What appears to matter more is not the absolute salary but where someone's pay falls relative to their peers in the same role.

### 6. The Importance of Sentiment: Satisfaction & Engagement (Part 1)

![Stacked bars for job satisfaction, job involvement, and environment satisfaction](<screenshots/6-The Importance of Sentiment_Satisfaction & Engagement (Part 1).png>)

Three satisfaction dimensions are laid out side by side, each as a set of stacked bars. The gradient is consistent across all of them. For job satisfaction, the attrition rate runs from 22.84% at 'Low' down to 11.33% at 'Very High'. Job involvement shows an even steeper gradient: 33.73% at 'Low', falling to 9.03% at 'Very High'. Environment satisfaction follows the same direction, from 25.35% to 13.45%. The visual consistency across all three charts makes the point without needing to state it: every satisfaction measure tracks directly with attrition.

### 7. The Importance of Sentiment: Satisfaction & Engagement (Part 2)

![Stacked bars for work-life balance and relationship satisfaction](<screenshots/7-The Importance of Sentiment_Satisfaction & Engagement (Part 2).png>)

The left panel isolates work-life balance, and it produces the sharpest contrast on the entire dashboard. The 'Bad' bar shows 31.25% attrition, more than double the rate for 'Better' (14.22%). 'Good' sits at 16.86% and 'Best' ticks back up slightly to 17.65%. On the right, relationship satisfaction follows a milder version of the same pattern. 'Low' sits at 20.65%, and the higher categories cluster between 14% and 15%. The spread is narrower here, suggesting this variable carries less weight in the decision to leave than work-life balance or job involvement do.

### 8. Exploring Interactions & Correlations

![Scatter plots and correlation bar chart for interaction analysis](<screenshots/8-Exploring Interactions & Correlations.png>)

This dashboard packs several views together. The correlation bar chart on the right ranks every variable by its linear association with attrition. Overtime leads at 0.246 (positive), while Total Working Years (-0.171), Job Level (-0.169), and Monthly Income (-0.160) show the strongest negative correlations. The scatter plot at the top left maps Total Working Years against Years With Current Manager, coloured by attrition status. The orange dots (leavers) cluster visibly at the low end of both axes. Below that, the salary hike versus performance rating scatter and a heatmap of companies worked versus training sessions both show no clear separation between leavers and stayers. Not every interaction produces a finding, and knowing which factors *do not* differentiate is just as useful.

### 9. Synthesised Findings & Actionable Insights

![Summary card with key attrition profile and retention recommendations](<screenshots/9-Synthesized Findings & Actionable Insights.png>)

The final story point steps back from the charts and presents the synthesised profile in plain text. The employee most at risk of leaving is young (under 30), single, early in their tenure, in a lower-level or sales-facing role, putting in overtime, travelling frequently, feeling underpaid relative to peers, and reporting poor work-life balance and low job involvement.

Four recommendations follow from this profile:

- Strengthen onboarding and early-career support
- Address overtime culture and workload distribution
- Run targeted compensation reviews for high-turnover roles
- Actively measure and act on engagement and satisfaction feedback

---

## Addressing the Research Questions

**RQ1: Which variables are most strongly associated with attrition?**

Three clusters of predictors stood out. Young age, single marital status, and short tenure form the demographic risk profile. On the job side, overtime (30.53%), frequent travel (24.91%), and certain roles (Sales Representative at 39.76%) carry the highest rates. Satisfaction metrics complete the picture, with work-life balance, job involvement, and environment satisfaction all showing clear gradients between 'Low' and 'Very High' groups. The correlation analysis confirmed overtime as the single strongest positive predictor at 0.246.

**RQ2: What patterns and interactions did visual EDA uncover?**

Tableau's interactive format exposed patterns that summary statistics alone would miss. The treemap made role-level disparity obvious at a glance. Stacked bar charts revealed a consistent gradient across every satisfaction dimension. The tenure line chart highlighted a sharp first-year drop-off that flattens after year seven. Scatter plots confirmed that leavers cluster at the low end of total working experience. They also showed that some expected interactions (salary hike vs. performance, training vs. prior companies) produced no visible separation, which is itself a useful result.

**RQ3: Did EDA surface non-obvious drivers?**

A few findings went against common assumptions. Distance from home showed almost no difference between leavers and stayers, despite often being cited as a turnover factor. The salary hike versus performance rating interaction was similarly flat. On the other hand, job involvement emerged as one of the strongest individual predictors (33.73% vs. 9.03%), yet it tends to receive less attention in traditional HR reviews than compensation or satisfaction scores do.

**RQ4: How can these findings inform retention strategies?**

The data points to four areas for intervention: onboarding and early-career support to tackle the first-year attrition spike, overtime and travel policy reviews for high-turnover roles, targeted compensation adjustments where peer-relative gaps exist, and ongoing measurement of engagement and satisfaction as leading indicators rather than annual check-ins.

---

## Key Findings at a Glance

| Factor | Attrition Rate | Baseline Comparison |
|---|---|---|
| Overtime: Yes | 30.53% | 10.44% (No) |
| Business Travel: Frequent | 24.91% | 8.00% (None) |
| Age Group: 18-20 | 57.14% | ~12% (36-39) |
| Work-Life Balance: Bad | 31.25% | 14.22% (Better) |
| Job Involvement: Low | 33.73% | 9.03% (Very High) |
| Sales Representative | 39.76% | 2.50% (Research Director) |
| Job Level 1 | 143 departures | 5 (Level 5) |
| Single employees | ~25% | ~11% (Married) |

---

## Dataset

**IBM HR Analytics Employee Attrition & Performance**

| | |
|---|---|
| **Source** | [Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) |
| **Records** | 1,470 employees |
| **Variables** | 35 |
| **Target** | Attrition (Yes / No) |

The dataset is a fictional simulation created by IBM data scientists, designed for attrition analysis. Two files are included in this repository: the main employee dataset and a pre-computed correlation matrix in long format used for the correlation bar chart.

---

## Repository Structure

```
.
├── data/
│   ├── WA_Fn-UseC_-HR-Employee-Attrition.csv    # Main dataset (1,470 records)
│   └── corr_long.csv                             # Correlation matrix (long format)
├── screenshots/                                   # Story point screenshots (1-9)
├── tableau/
│   └── IBM Attrition EDA.twbx                    # Packaged Tableau workbook
├── .gitignore
├── LICENSE
└── README.md
```

---

## Tools

- **Tableau Desktop / Tableau Public** for all visualisations, dashboards, and the story narrative
- **IBM HR Analytics dataset** from Kaggle

---

## Contributors

This was a refactored version of the MsBA group assignment for BAA5083 Advanced Business Analytics and Visualisation, Sunway University

- Wai Yan Moe
- Ameiyrul Hassan bin Ashruff Hassan
- Yew Yen Bin

---

## Licence

This project is licensed under the [MIT Licence](LICENSE).

The IBM HR Analytics dataset is publicly available on Kaggle and was created by IBM data scientists as a fictional simulation for analytical practice.
