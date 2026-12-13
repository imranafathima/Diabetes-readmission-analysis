# Diabetes Hospital Readmission Analysis (Excel)

Which diabetic hospital patients are most likely to return within 30 days? An Excel analysis of 99,343 real, de-identified hospital encounters using Power Query, the Data Model, PivotTables and slicers.

![Dashboard overview](dashboard_overview.png)

## Question

A hospital wants to reduce avoidable readmissions. Which patients are at the highest risk of returning within 30 days, and where should follow-up care be focused?

## Data

UCI Machine Learning Repository, *Diabetes 130-US Hospitals for Years 1999-2008* (101,766 encounters, 130 US hospitals, de-identified). Licence: CC BY 4.0.

> Clore, J., Cios, K., DeShazo, J., & Strack, B. (2014). Diabetes 130-US Hospitals for Years 1999-2008 [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5230J

The raw data is not included here. Download `diabetic_data.csv` and `IDS_mapping.csv` from the link above. This is an independent analysis for learning purposes and was not reviewed or endorsed by the dataset authors. After cleaning: **99,343 encounters from 69,990 patients**.

## Method

1. **Cleaned the data in Power Query.** Replaced `?` with null, removed 19 columns that were mostly empty or almost constant, and excluded 2,423 encounters that ended in death or hospice, because those patients cannot be readmitted. Every step is listed in the `Cleaning_Log` sheet of the workbook.
2. **Defined the metric.** Readmission rate = encounters labelled `<30` divided by all encounters = 11,314 / 99,343 = **11.4%**.
3. **Analysed** rates by prior inpatient visits, prior ER visits, discharge type, age, stay length, HbA1c testing, medication change and diagnosis group, using PivotTables and the Excel Data Model.
4. **Built the dashboard** with KPI cards, charts, a heat map, a top-5 high-risk segment table and slicers. Only segments with at least 200 encounters are ranked, because rates for small groups are unstable.

![Power Query applied steps](cleaning_steps.png)

## Key findings

These are associations in the data, not proof of cause and effect.

1. **Repeat hospital stays are the strongest warning sign.** Patients with 3 or more inpatient stays in the previous year were readmitted 26.4% of the time, against 8.6% for patients with none. The rate rises at every step: 8.6%, 13.3%, 17.9%, 26.4%.
2. **A small group accounts for many readmissions.** Patients with 2 or more previous stays are 14.2% of encounters (14,114 of 99,343) but 27.5% of readmissions (3,108 of 11,314). These figures are calculated from the pivot counts.
3. **Discharge destination matters.** Patients discharged to other facilities were readmitted 20.1% of the time and those discharged to skilled nursing facilities 14.7%, against 9.3% for patients discharged home.
4. **Previous emergency visits point the same way.** 2 or more emergency visits in the previous year: 21.7%; none: 10.7%.
5. **Age is a weaker signal than previous hospital use.** Among patients aged 30 and over, rates only range from 9.8% to 12.6%. The highest-risk segment with at least 200 encounters is ages 60-70, 3 or more previous stays, 4-6 day stay: 29.9% (472 encounters).

## Dashboard

Clicking a slicer updates every number and chart. The example below is filtered to one discharge type.

![Filtered dashboard](dashboard_filtered.png)

![Heat map and top segments](heatmap_closeup.png)

## Recommendations

1. Flag patients with 2 or more inpatient stays in the previous year at discharge, with a follow-up call within 72 hours and a visit within 7 days.
2. Add a structured hand-over and a 48-hour check-in for patients discharged to skilled nursing or other facilities.
3. Investigate HbA1c testing and medication-change patterns with more clinical detail before acting on them.

## Limitations

- Data covers 1999-2008 in US hospitals, so it may not describe current practice or other countries.
- Associations are not causes.
- A patient can appear in more than one encounter, so encounters are not fully independent.
- The dataset has no dates. `>30` and `NO` are both counted as not readmitted within 30 days.

## Files

- `Diabetes_Readmission_Dashboard.xlsx`: cleaned data model, pivots, dashboard and Cleaning_Log. Open it in Excel (slicers need Excel to work).
- `.png` files: screenshots used in this README.

## Author

IMRANA FATHIMA A 
[Connect with me](https://www.linkedin.com/in/imranafathima/)
