Data-Visualization-Group-Project
<div align="center">

# Screen Time and Student Wellbeing

### An Interactive Dashboard for Exploring Social Media Usage, Sleep Patterns, and Perceived Academic Impact

**CCS3133 Information Visualisation · Group Project · Yalda Group (BCS3B)**
School of Computing and Informatics, Albukhary International University

![Tableau](https://github.com/Yalda-Ashrafi/Data-Visualization-Group-Project_Social-Media-Student-Wellbeing-Dashboard/blob/15b486d55417557f5fa9ea5c1e9e70e43219f081/Screenshot%202026-12-22%20163231.png)
![Python](https://github.com/Yalda-Ashrafi/Data-Visualization-Group-Project_Social-Media-Student-Wellbeing-Dashboard/blob/15b486d55417557f5fa9ea5c1e9e70e43219f081/Screenshot%202026-12-22%20163320.png)
![pandas](https://github.com/Yalda-Ashrafi/Data-Visualization-Group-Project_Social-Media-Student-Wellbeing-Dashboard/blob/15b486d55417557f5fa9ea5c1e9e70e43219f081/Screenshot%202026-12-22%20163401.png)
![Google Colab](https://github.com/Yalda-Ashrafi/Data-Visualization-Group-Project_Social-Media-Student-Wellbeing-Dashboard/blob/15b486d55417557f5fa9ea5c1e9e70e43219f081/Screenshot%202026-12-22%20163420.png)
![Kaggle](https://github.com/Yalda-Ashrafi/Data-Visualization-Group-Project_Social-Media-Student-Wellbeing-Dashboard/blob/15b486d55417557f5fa9ea5c1e9e70e43219f081/Screenshot%202026-12-22%20163438.png)

![Kaggle](https://github.com/Yalda-Ashrafi/Data-Visualization-Group-Project_Social-Media-Student-Wellbeing-Dashboard/blob/15b486d55417557f5fa9ea5c1e9e70e43219f081/Screenshot%202026-12-22%20163504.png)

![Screenshot](https://github.com/Yalda-Ashrafi/Data-Visualization-Group-Project_Social-Media-Student-Wellbeing-Dashboard/blob/15b486d55417557f5fa9ea5c1e9e70e43219f081/Screenshot%202026-12-22%20163759.png)
![Screenshot 1](https://github.com/Yalda-Ashrafi/Data-Visualization-Group-Project_Social-Media-Student-Wellbeing-Dashboard/blob/15b486d55417557f5fa9ea5c1e9e70e43219f081/Screenshot%202026-12-22%20163759.png)
![screenshot 2](https://github.com/Yalda-Ashrafi/Data-Visualization-Group-Project_Social-Media-Student-Wellbeing-Dashboard/blob/15b486d55417557f5fa9ea5c1e9e70e43219f081/Screenshot%202026-12-22%20163945.png)
</div>

---

##  Table of Contents

- [About the Project](#-about-the-project)
- [Key Findings](#-key-findings)
- [Dashboard Preview](#-dashboard-preview)
- [Dataset](#-dataset)
- [Project Workflow](#-project-workflow)
- [Data Preprocessing](#-data-preprocessing)
- [Exploratory Data Analysis](#-exploratory-data-analysis)
- [Visualisations](#-visualisations)
- [Interactive Dashboard Features](#-interactive-dashboard-features)
- [Repository Structure](#-repository-structure)
- [How to Use This Repository](#-how-to-use-this-repository)
- [Team](#-team)

---

##  About the Project

Social media is part of almost every student's day. This project explores how students' social media use relates to their **sleep**, **mental health** and **perceived academic performance**, and presents these relationships in an **interactive Tableau dashboard** that students, lecturers and student-support services can use to make data-driven decisions.

**Project objective:** explore patterns of social media use among students and examine how that use relates to sleep, mental health and perceived academic impact, through exploratory data analysis and an interactive Tableau dashboard.

**Research questions**

| # | Question |
|---|---|
| RQ1 | How do daily usage hours and preferred platforms differ by academic level, gender and country? |
| RQ2 | What is the relationship between daily social media use and sleep hours per night? |
| RQ3 | How are social media use and addiction score related to mental health score? |
| RQ4 | How do usage, sleep and addiction differ between students who do and do not report an academic impact? |

**Project area:** Social Media (user engagement analysis), with a secondary link to Education (student performance analysis).

---

##  Key Findings

| | Finding |
|---|---|
|  **64%** of students feel social media hurts their studies (453 of 705) |
|  Students spend **4.9 hours a day** on social media on average |
|  Heavier use goes with less sleep (**Spearman ρ = −0.81**), about 43 minutes less sleep per extra hour of use |
|  Average sleep falls from **8.2 h** (under 3 h of use) to **5.1 h** (7 h or more) |
|  Addiction score has the strongest link with mental health (**ρ = −0.95**) |
|  WhatsApp (6.5 h) and TikTok (5.3 h) users spend the most time online; LinkedIn users the least (2.5 h) |
|  High-school students use social media most (5.5 h) and sleep least, but only 27 are in the sample |

> The data come from a one-time, self-reported survey, so these results show **associations**, not causes.

---

### Deep dive dashboard
![Deep dive dashboard](screenshots/deep_dive.png)

---

##  Dataset

| Property | Details |
|---|---|
| **Name** | Students' Social Media Addiction |
| **Source** | [Kaggle](https://www.kaggle.com/code/talha421/student-social-media-addiction-analysis/input) (public dataset, CC0) |
| **Description** | Survey data on students' social media usage and addiction levels; each row is one student |
| **Records** | 705 students |
| **Variables** | 13 original (24 after preprocessing) |
| **Coverage** | 110 countries · 12 platforms · High School, Undergraduate and Graduate students · ages 18–24 |

<details>
<summary><b>Click to see all 13 original variables</b></summary>

| Variable | Description | Data type | Measurement level |
|---|---|---|---|
| Student_ID | Unique identifier for each student | Integer | Nominal |
| Age | Age in years | Integer | Ratio |
| Gender | Gender of the student | Text | Nominal |
| Academic_Level | High School, Undergraduate or Graduate | Text | Ordinal |
| Country | Country of the student | Text | Nominal |
| Avg_Daily_Usage_Hours | Average hours per day on social media | Decimal | Ratio |
| Most_Used_Platform | Platform the student uses most | Text | Nominal |
| Affects_Academic_Performance | Whether social media affects their studies (Yes/No) | Text | Nominal |
| Sleep_Hours_Per_Night | Average hours of sleep per night | Decimal | Ratio |
| Mental_Health_Score | Self-rated mental health (higher = better) | Integer | Ordinal |
| Relationship_Status | Single, In Relationship or Complicated | Text | Nominal |
| Conflicts_Over_Social_Media | Number of conflicts over social media | Integer | Ratio |
| Addicted_Score | Social media addiction score (higher = more addicted) | Integer | Ordinal |

</details>

---

## Project Workflow

```
 ┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐
 │ a. Dataset       │──▶│ b. Data          │──▶│ c. Exploratory   │──▶│ d. Data          │──▶│ e. Interactive   │
 │    Selection     │   │    Preprocessing │   │    Data Analysis │   │    Visualisation │   │    Dashboard     │
 │   (Abdulaziz)    │   │     (Benat)      │   │     (Amir)       │   │     (Yalda)      │   │     (Yalda)      │
 └──────────────────┘   └──────────────────┘   └──────────────────┘   └──────────────────┘   └──────────────────┘
     Google Colab           Google Colab           Google Colab          Tableau Public         Tableau Public
```

---

##  Data Preprocessing

The raw file was never edited. Every check ran on a copy, every decision was logged, and the cleaned file passed **15 of 15** automated validation checks.

| Check | Result | Action |
|---|---|---|
| Missing values | 0 of 9,165 cells | None needed |
| Exact duplicate rows | 0 | None needed |
| Near-duplicates | 2 (IDs 242 and 274) | Kept and flagged |
| Incorrect values | 0 | None needed |
| Inconsistent formats | 0 | None needed |
| Outliers (IQR rule) | 3 usage values: 1.5 h, 8.4 h, 8.5 h | Kept and flagged |
| Invalid observations | 0 | None needed |

**Before vs after**

| | Original | Final (`students_dashboard_ready.csv`) |
|---|---|---|
| Records | 705 | 705 (no student removed) |
| Variables | 13 | 24 (+11 derived columns) |
| Original values changed | — | 0 |

**11 added columns** (each rebuilt and checked: 11 of 11 passed): `Usage_Band`, `Sleep_Band`, `Sleeps_Under_7h`, `Addiction_Level`, `Mental_Health_Level`, `Academic_Impact_Flag`, `Academic_Level_Order`, `Country_Group_Size`, `Country_Grouped`, `Flag_Near_Duplicate`, `Flag_Usage_Outlier`.

---

##  Exploratory Data Analysis

Techniques used: descriptive statistics, frequency analysis, histograms, box plots, normality tests (Shapiro–Wilk), Spearman correlation, Mann–Whitney U, Kruskal–Wallis and chi-square tests.

| Relationship | Spearman ρ | Strength |
|---|---|---|
| Usage ↔ Sleep | −0.81 | Very strong negative |
| Usage ↔ Mental health | −0.80 | Very strong negative |
| Usage ↔ Addiction | +0.84 | Very strong positive |
| Addiction ↔ Mental health | −0.95 | Very strong negative |
| Sleep ↔ Mental health | +0.73 | Strong positive |

All numeric variables are non-normal (Shapiro–Wilk p < 0.05), so rank-based (non-parametric) methods were used.

---

## Visualisations

Seven charts were built in Tableau Public, each titled with the question it answers:

| # | Chart | Question it answers |
|---|---|---|
| 1 | Bar chart + parameter | How do the platforms compare? (switch between usage, sleep, mental health and addiction) |
| 2 | Donut chart | How many students feel social media hurts their studies? |
| 3 | Histogram | How long do students spend on social media each day? |
| 4 | Scatter plot + trend line + 7-hour reference line | Do heavier users sleep less? |
| 5 | Dual-axis line chart | As usage rises, what happens to sleep and mental health? |
| 6 | Box plot + annotation | Which academic level uses social media most? |
| 7 | Filled map | Where do students use social media most? |

Plus **5 KPI tiles**: 705 students · 4.9 h average daily use · 6.9 h average sleep · 6.2/10 mental health · 64% academic harm.

---

##  Interactive Dashboard Features

| Feature | Details |
|---|---|
| **2 linked dashboards** | *Overview* (summary) and *Deep dive* (map + distribution) |
| **6 filters** | Academic Level · Gender · Most Used Platform · Country Grouped · Affects Academic Performance · Avg Daily Usage Hours (slider) |
| **1 parameter** | *Compare platforms by* switches the bar chart's measure; the title updates automatically |
| **Actions** | *Click a platform* filters the other charts · *Hover impact* highlights the same group · *Click a country* filters the histogram |
| **Navigation** | `Explore by country →` and `← Back to overview` buttons |
| **Design** | Question-style titles, axis titles with units, consistent colours (No = light blue, Yes = green), legends where colour carries meaning |

---

##  Repository Structure

Work was done on one branch per team member and merged into `main` through pull requests.

| Branch | Owner | Contents |
|---|---|---|
| `main` | Team | Final merged project, report and README |
| `abulaziz-dataset` | Abdulaziz | `Dataset_Description.ipynb`, `Final_Dataset_Description.ipynb`, original and final datasets |
| `benat-preprocessing` | Benat | Data preprocessing and quality assessment notebook, cleaning outputs |
| `amir-eda` | Amir | EDA notebook, statistical outputs (`descriptive_statistics.csv`, `correlation_pairs.csv`, `spearman_matrix.csv`, …) and figures |
| `yalda-dashboard` | Yalda | Tableau workbook (`Yalda_Group_Social_Media_and_Student_Wellbeing`) and dashboard screenshots |

---

##  How to Use This Repository

**View the dashboard (no install needed)**
1. Open the [Tableau Public link](PASTE_YOUR_TABLEAU_PUBLIC_LINK_HERE).
2. Start on **Overview**, use the filters on the right, and click any bar to filter the other charts.
3. Click **Explore by country →** to open the **Deep dive** dashboard.

**Open the workbook in Tableau**
1. Install the free [Tableau Public](https://public.tableau.com/app/discover) desktop app.
2. Download the workbook and `students_dashboard_ready.csv` into the **same folder**.
3. Open the workbook. If Tableau asks for the data source, point it to `students_dashboard_ready.csv`.

**Run the notebooks**
1. Open any `.ipynb` file and click **Open in Colab**.
2. Upload the CSV files when asked, then choose **Runtime → Run all**.

---

## Team

| Member | Student ID | Role |
|---|---|---|
| **Yalda Ashrafi** (Group Leader) | AIU24102294 | Visualisation & Dashboard Developer: Tableau dashboard, visualisations, team coordination, report integration |
| **Abdulaziz Taju Mohammedyasin** | AIU24102453 | Dataset & Research Coordinator: dataset description, variables, data types, objective and research questions |
| **Benat Siraj Ahmed** | AIU24102456 | Data Preprocessing Specialist: data quality assessment, cleaning, outlier detection, preprocessing method |
| **Amir Wuhab Nurhussen** | AIU24102454 | EDA & Data Analysis Specialist: descriptive statistics, distributions, correlations, interpretation |

**Lecturer:** Assoc Prof Ts Dr Leelavathi Rajamanickam
**Course:** CCS3133 Information Visualisation, Albukhary International University

---


