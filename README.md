# 💊 Analysis on the Effect of Drugs
> A multi-page Power BI dashboard analysing drug-related incidents, demographic patterns, temporal trends, and crime correlations across 20,181 recorded cases.

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4?style=flat)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat)
![Pages](https://img.shields.io/badge/Report%20Pages-27-blueviolet?style=flat)

---

## 📌 Project Overview

This Power BI project explores the relationship between drug use and crime, hospital admissions, demographic patterns, and police activity. The report is designed to help analysts, public health officers, and policymakers understand the multi-dimensional impact of drug use across different population groups and locations.

---

## 📊 Dashboard Preview

| Page | Title | Description |
|------|-------|-------------|
| 1 | **Home** | KPI overview, monthly trends, drug type breakdown, crime correlation |
| 2 | **Demography** | Age, gender, income distribution, location-based overdose trends |
| 3 | **Trends** | Hour-by-day heatmap, monthly patterns, hourly breakdown |
| 4 | **Conclusion** | Police activity analysis, crime types, violent vs non-violent by drug |

> 📸 Full screenshots available in [`assets/screenshots/`](./assets/screenshots/)

---

## 🔑 Key Metrics

| Metric | Value |
|--------|-------|
| Total Incidents | **20,181** |
| Repeated Offenders | **33%** |
| Overdose Rate | **50%** |
| Hospital Admission Rate | **50%** |
| Report Pages | **27** |
| Drug Types Analysed | **4** |

---

## 📂 Project Structure

```
drug-effects-analysis/
│
├── 📁 assets/
│   └── 📁 screenshots/          # Dashboard page screenshots
│       ├── 01_home_overview.png
│       ├── 02_demographic_insights.png
│       ├── 03_trends.png
│       └── 04_conclusion.png
│
├── 📁 data/
│   └── drug_data.csv            # Source dataset (see Data section below)
│
├── 📁 docs/
│   ├── data_dictionary.md       # Field definitions and descriptions
│   └── dax_measures.md          # All DAX measures with explanations
│
├── Drug_Effects_Analysis.pbix   # Main Power BI report file
└── README.md
```

---

## 📋 Report Pages Breakdown

### Page 1 — Home Overview
The landing page gives a high-level snapshot of all incidents.

**Visuals included:**
- 4 KPI cards: Total Incidents, Repeated Offenders %, Overdose Rate, Hospital Admission Rate
- Line chart: Monthly Trend of All Incidents (Jan–Dec)
- Donut chart: Breakdown of Incidents by Drug Type
- Line chart: Hospital Admissions Over Time by Drug Type
- Table: Correlation between Drug Type and Crime (Assault, Burglary, Theft, Vandalism)

**Key insight:** All four drug types account for a near-equal share of incidents (~25% each), suggesting no single substance dominates the dataset.

---

### Page 2 — Demographic Insights
Breaks down who is affected and where.

**Visuals included:**
- Stacked bar chart: Incident Volume by Age Group and Drug Type
- Clustered bar chart: Overdose Rate by Age Group (Yes/No)
- Clustered bar chart: Gender and Age Distribution of Incidents
- Donut chart: Incident Distribution by Socioeconomic Status
- Clustered bar chart: Location-Based Overdose Trends (Urban, Downtown, Suburb, Rural)

**Key insights:**
- Age group **30–41** has the highest incident volume (~2.3K per drug type)
- **Low income** accounts for nearly 50% of all incidents
- **Urban areas** lead all locations with 12.1K total incidents
- Males significantly outnumber females in the 30–41 age bracket

---

### Page 3 — Trends
Explores when incidents occur.

**Visuals included:**
- Matrix heatmap: Incidents by Hour (0–23) and Day of Week
- Line chart: Total Incident by Day of Week
- Area/line chart: Monthly Trend of Incidents by Drug Type
- Horizontal bar chart: Hourly Breakdown of Incidents (3-hour bands)

**Key insights:**
- **Wednesday** records the highest daily total (2,931 incidents)
- Midnight on Sundays shows a notable spike (138 incidents at hour 0)
- Hourly distribution is remarkably **uniform** (~2.5K per 3-hour window), suggesting no clear peak time
- Mid-year months (Jul–Aug) show slightly elevated activity

---

### Page 4 — Conclusion
Focuses on law enforcement response and crime classification.

**Visuals included:**
- Line/area chart: Police Activity Response Analysis (Investigating, Responding, Patrolling)
- Stacked bar chart: Police Activity by Location
- Bar chart: Distribution of Incidents by Crime Type
- Horizontal stacked bar: Crime Categories by Drug Type (Violent, Non-Violent, Other)

**Key insights:**
- **Investigating** (6,817) far exceeds Responding (6,690) and Patrolling (6,674)
- **Theft** is the most common crime type (6.1K)
- **Methamphetamine** shows the highest association with violent crime
- Urban areas dominate all police activity categories

---

## 🧪 Data

### Source
The dataset (`drug_data`) contains records of drug-related incidents with the following key fields:

| Field | Description |
|-------|-------------|
| `Drug_Type` | Type of drug involved (Cocaine, Heroin, Marijuana, Methamphetamine) |
| `Age_Group` | Age bracket of the individual (18–29, 30–41, 42–53, 54–65) |
| `Gender` | Male / Female |
| `Income_Status` | Low / Middle / High Income |
| `Location` | Urban, Downtown, Suburb, Rural |
| `Crime_Type` | Assault, Burglary, Theft, Vandalism |
| `Hospital_Admission` | Yes / No |
| `Overdose` | Yes / No |
| `TimeGroup` | Time band of incident (e.g., 12:00 AM – 2:59 AM) |
| `Day` | Day of the week |
| `Month` | Month of the year |
| `Police_Activity` | Investigating / Responding / Patrolling |

> ⚠️ **Note:** The raw dataset is not included in this repo due to sensitivity. A sample/anonymised version may be added in a future update. See [`docs/data_dictionary.md`](./docs/data_dictionary.md) for full field definitions.

### Drug Type Distribution

| Drug | Incidents | Share |
|------|-----------|-------|
| Methamphetamine | ~5,059 | 25.09% |
| Cocaine | ~5,054 | 25.07% |
| Heroin | ~5,040 | 24.99% |
| Marijuana | ~5,013 | 24.85% |

### Crime Correlation Table

| Drug Type | Assault | Burglary | Theft | Vandalism |
|-----------|---------|----------|-------|-----------|
| Cocaine | 1,017 | 1,425 | 1,573 | 1,044 |
| Heroin | 1,054 | 1,515 | 1,488 | 987 |
| Marijuana | 982 | 1,490 | 1,546 | 997 |
| Methamphetamine | 985 | 1,496 | 1,542 | 1,040 |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Microsoft Power BI Desktop** | Report building, visualisations, layout |
| **DAX (Data Analysis Expressions)** | Calculated measures (KPIs, rates, scores) |
| **Power Query (M Language)** | Data transformation and cleaning |

---

## ⚙️ DAX Measures Used

Key measures created for this report:

```dax
-- Overdose Rate
Overdose Rate =
DIVIDE(
    COUNTROWS(FILTER(drug_data, drug_data[Overdose] = "Yes")),
    COUNTROWS(drug_data)
)

-- Hospital Admission Rate
Hospital Admission Rate =
DIVIDE(
    COUNTROWS(FILTER(drug_data, drug_data[Hospital_Admission] = "Yes")),
    COUNTROWS(drug_data)
)

-- Repeated Offender %
Repeated Offender % =
DIVIDE(
    COUNTROWS(FILTER(drug_data, drug_data[Repeated_Offender] = "Yes")),
    COUNTROWS(drug_data)
)

-- Crime Overdose Score (used in location trend chart)
Crime_Overdose_Score =
CALCULATE(
    COUNTROWS(drug_data),
    drug_data[Overdose] = "Yes",
    drug_data[Crime_Type] <> BLANK()
)
```

> Full list of measures with descriptions: [`docs/dax_measures.md`](./docs/dax_measures.md)

---

## 🚀 How to Use

1. **Clone or download** this repository
2. Open `Drug_Effects_Analysis.pbix` in **Power BI Desktop**
3. When prompted, connect to the data source:
   - Go to **Home → Transform Data → Data Source Settings**
   - Update the file path to point to `data/drug_data.csv`
4. Click **Refresh** to load the data
5. Navigate through pages using the left sidebar or the tabs at the bottom

### Requirements
- Power BI Desktop (free) — [Download here](https://powerbi.microsoft.com/desktop/)
- Windows OS (Power BI Desktop is Windows-only)

---

## 📸 Screenshots

### Home Overview
![Home](./assets/screenshots/01_home_overview.png)

### Demographic Insights
![Demography](./assets/screenshots/02_demographic_insights.png)

### Trends
![Trends](./assets/screenshots/03_trends.png)

### Conclusion
![Conclusion](./assets/screenshots/04_conclusion.png)

---

## 🙋 Author

**ADAEZE DIKE**
- GitHub: [@adaezedike](https://github.com/adaezedike)

---

## 📄 License

This project is for educational and portfolio purposes.

---

*Built with Power BI Desktop · DAX · Power Query*
