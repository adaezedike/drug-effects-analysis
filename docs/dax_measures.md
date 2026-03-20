# ⚙️ DAX Measures — Drug Effects Analysis

All custom DAX measures created in the Power BI report, organised by category.

---

## 📊 KPI Measures

### Total Incidents
```dax
Total Incidents = COUNTROWS(drug_data)
```
Counts all rows in the dataset. Used in the headline KPI card on the Home page.

---

### Overdose Rate
```dax
Overdose Rate =
DIVIDE(
    COUNTROWS(FILTER(drug_data, drug_data[Overdose] = "Yes")),
    COUNTROWS(drug_data)
)
```
Percentage of incidents that resulted in an overdose. Displayed as 50% on the Home KPI card.

---

### Hospital Admission Rate
```dax
Hospital Admission Rate =
DIVIDE(
    COUNTROWS(FILTER(drug_data, drug_data[Hospital_Admission] = "Yes")),
    COUNTROWS(drug_data)
)
```
Percentage of individuals who were hospitalised following an incident.

---

### Repeated Offender %
```dax
Repeated Offender % =
DIVIDE(
    COUNTROWS(FILTER(drug_data, drug_data[Repeated_Offender] = "Yes")),
    COUNTROWS(drug_data)
)
```
Share of incidents involving a known repeat offender. Shown as 33% on the Home page.

---

## 📍 Location Measures

### Crime Overdose Score
```dax
Crime_Overdose_Score =
CALCULATE(
    COUNTROWS(drug_data),
    drug_data[Overdose] = "Yes",
    drug_data[Crime_Type] <> BLANK()
)
```
Counts incidents where both an overdose occurred and a crime type was recorded. Used in the Location-Based Overdose Trends chart on the Demography page.

---

## 📅 Time Measures

### Total Incident by Day
```dax
Total Incident by Day = COUNTROWS(drug_data)
```
Simple count used in the day-of-week line chart on the Trends page, aggregated by the `Day` field.

---

## 🚔 Police Measures

### Police Response Count
```dax
Police Response Count =
CALCULATE(
    COUNTROWS(drug_data),
    drug_data[Police_Activity] = "Responding"
)
```
Filters to only Responding activity. Similar measures exist for Investigating and Patrolling.

---

## Notes

- All rates are formatted as percentages in the report (0.00% format)
- Measures use `DIVIDE()` instead of `/` to safely handle division by zero
- Context transitions are handled automatically by Power BI visuals using row/filter context
