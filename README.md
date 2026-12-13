# Diabetes-readmission-analysis
Diabetes hospital readmission analysis using Excel, Power Query, PivotTables and an interactive dashboard.
# Diabetes Hospital Readmission Analysis (Excel)

Which diabetic hospital patients are most likely to return within 30 days? An Excel analysis of 99,343 real, de-identified hospital encounters using Power Query, the Data Model, PivotTables and slicers.

![Dashboard overview](docs/dashboard_overview.png)

## Results at a glance

- Overall 30-day readmission rate: **11.4%** (11,314 of 99,343 encounters)
- Patients with 3 or more inpatient stays in the previous year: **26.4%**, against **8.6%** for patients with none
- Patients discharged to other facilities: **20.1%**, against **9.3%** for patients discharged home
- Patients with 2 or more previous inpatient stays are 14.2% of encounters but 27.5% of readmissions

## Business question

A hospital wants to reduce avoidable readmissions. Which patients are at the highest risk of returning within 30 days, and where should follow-up care be focused?

## Data

UCI Machine Learning Repository, *Diabetes 130-US Hospitals for Years 1999-2008*: 101,766 encounters from 130 US hospitals. De-identified. Licence: CC BY 4.0.

> Clore, J., Cios, K., DeShazo, J., & Strack, B. (2014). Diabetes 130-US Hospitals for Years 1999-2008 [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5230J

The raw data is not included in this repository. See `data/README.md` for the download link. This is an independent analysis for learning and portfolio purposes and was not reviewed or endorsed by the dataset authors.

After cleaning: **99,343 encounters from 69,990 patients**.

## What I did

1. **Cleaned the data in Power Query.** Replaced `?` with null, removed 19 columns (weight 96.9% missing, payer_code 39.6%, medical_specialty 49.1%, and 16 rarely used medication columns), and excluded 2,423 encounters that ended in death or hospice, because those patients cannot be readmitted.
2. **Created analysis columns:** readmission flag, age group, stay length, prior inpatient and ER visit bands, HbA1c tested, medication change, admission type, discharge type, diagnosis group, and a combined segment.
3. **Defined the metric:** readmission rate = encounters labelled `<30` divided by all encounters.
4. **Analysed** rates by age, prior inpatient visits, prior ER visits, stay length, discharge type, admission type, diagnosis group, HbA1c testing and medication change, using PivotTables and the Excel Data Model.
5. **Ranked patient segments** (age group, prior inpatient visits, stay length). Only segments with at least 200 encounters are shown, because rates for small groups are unstable (74 segments qualified).
6. **Built an interactive dashboard** with KPI cards, charts, a heat map, a top-5 risk table and slicers.

The full list of cleaning steps is in the `Cleaning_Log` sheet of the workbook.

![Power Query applied steps](docs/cleaning_steps.png)

## Key findings

All findings are associations in this dataset, not proof of cause and effect.

1. **Repeat hospital stays are the strongest warning sign.** Patients with 3 or more inpatient stays in the previous year were readmitted 26.4% of the time (6,814 encounters), compared with 8.6% for patients with none (66,245 encounters). The rate rises at every step: 8.6%, 13.3%, 17.9%, 26.4%.
2. **A small group accounts for a large share of readmissions.** Patients with 2 or more previous inpatient stays are 14.2% of encounters (14,114) but 27.5% of readmissions (3,108), with a combined rate of 22.0%.
3. **Discharge destination matters.** Patients discharged to other facilities or institutions were readmitted 20.1% of the time (6,842 encounters) and those discharged to skilled nursing facilities 14.7% (13,954), compared with 9.3% for patients discharged home (60,234).
4. **Previous emergency visits point the same way.** Patients with 2 or more emergency visits in the previous year were readmitted 21.7% of the time (3,620 encounters), compared with 10.7% for patients with none (88,249).
5. **Age is a weaker signal than previous hospital use.** Among patients aged 30 and over, rates only range from 9.8% to 12.6%. The highest-risk segment with at least 200 encounters is ages 60-70 with 3 or more previous inpatient stays and a 4-6 day stay: 29.9% (472 encounters).

Also noted: patients whose HbA1c was tested had a lower rate (9.9%) than those not tested (11.7%), and patients whose medication was changed had a higher rate (12.0%) than those with no change (10.8%). These groups probably differ in other ways, so read them as associations only.

## Recommendations

1. **Flag high-use patients at discharge.** Mark any patient with 2 or more inpatient stays in the previous year, arrange a follow-up call within 72 hours and a clinic visit within 7 days, and track their 30-day readmission rate monthly (baseline: 22.0%).
2. **Strengthen hand-overs to facilities.** For patients discharged to skilled nursing or other facilities, add a structured hand-over and a check-in call within 48 hours (baseline: 14.7% and 20.1%).
3. **Investigate before acting on medication and HbA1c patterns.** Review whether testing and medication changes reflect sicker patients or differences in care, using more clinical detail.

## Dashboard

The dashboard has five KPI cards, five charts, a heat map of readmission rate by age and prior inpatient visits, a top-5 high-risk segment table, and slicers for age group, admission type, discharge type, diagnosis group and gender. Clicking a slicer updates every number and chart. The example below is filtered to one discharge type.

![Filtered dashboard](docs/dashboard_filtered.png)

![Heat map and top segments](docs/heatmap_closeup.png)

A one-page summary is in `docs/Diabetes_Readmission_One_Page_Summary.pdf`.

## Limitations

- The data covers 1999-2008 in US hospitals, so it may not describe current practice or other countries.
- The analysis shows associations and does not establish causation.
- A patient can appear in more than one encounter, so encounters are not fully independent.
- The dataset has no dates. `>30` and `NO` are both counted as not readmitted within 30 days.
- Some columns were removed because of missing data, and 2,423 encounters ending in death or hospice were excluded.

## Repository contents

- `Diabetes_Readmission_Dashboard.xlsx`: cleaned data model, pivots, dashboard, README and Cleaning_Log sheets
- `docs/`: dashboard screenshots, one-page summary
- `data/README.md`: where to download the dataset

## How to use the workbook

Open the workbook in Excel and go to the `Dashboard` sheet. Click a slicer button to filter, hold Ctrl to pick several, and click the clear-filter icon to reset. To refresh from the source data (Windows Excel), download the dataset, save `diabetic_data.csv` as `C:\Projects\diabetic_data.csv`, then choose Data > Refresh All.

## Skills demonstrated

Data cleaning and transformation (Power Query), data modelling (Excel Data Model), PivotTables and PivotCharts, KPI and dashboard design, conditional formatting, data-quality documentation, and writing findings with limitations.

## Author

IMRANA FATHIMA A , linkedin.com/in/imranafathima
