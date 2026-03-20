# 📖 Data Dictionary — drug_data

This document describes all fields in the `drug_data` dataset used in the Power BI report.

---

## Table: `drug_data`

| Field Name | Data Type | Description | Example Values |
|------------|-----------|-------------|----------------|
| `Drug_Type` | Text | Type of drug involved in the incident | Cocaine, Heroin, Marijuana, Methamphetamine |
| `Age_Group` | Text | Age bracket of the individual | 18–29, 30–41, 42–53, 54–65 |
| `Gender` | Text | Gender of the individual | Male, Female |
| `Income_Status` | Text | Socioeconomic income bracket | Low Income, Middle Income, High Income |
| `Location` | Text | Area type where the incident occurred | Urban, Downtown, Suburb, Rural |
| `Crime_Type` | Text | Type of crime associated with the incident | Assault, Burglary, Theft, Vandalism |
| `Hospital_Admission` | Text | Whether the individual was hospitalised | Yes, No |
| `Overdose` | Text | Whether the individual overdosed | Yes, No |
| `Repeated_Offender` | Text | Whether the individual is a repeat offender | Yes, No |
| `Police_Activity` | Text | Type of police response | Investigating, Responding, Patrolling |
| `TimeGroup` | Text | 3-hour time band when incident occurred | 12:00 AM – 2:59 AM, 6:00 AM – 8:59 AM, etc. |
| `Day` | Text | Day of the week | Sun, Mon, Tue, Wed, Thu, Fri, Sat |
| `Month` | Text | Month of the year | Jan, Feb, Mar, ... Dec |
| `Hour` | Whole Number | Hour of the incident (0–23) | 0, 1, 2, ... 23 |
| `Crime_Overdose_Score` | Whole Number | Computed score linking crime to overdose events | Numeric |

---

## Notes

- All text fields use consistent casing (title case)
- No null values are expected in `Drug_Type`, `Age_Group`, `Gender`, or `Location`
- `TimeGroup` is a derived field based on the `Hour` column
- `Crime_Overdose_Score` is a DAX calculated column — not present in the raw CSV
