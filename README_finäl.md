# Future Data Lab: EV Charging Patterns in Kenya

**Course:** DSA 1080A, Programming for Data Science (USIU-Africa)
**Project:** 02, Electric Mobility and Charging Patterns
**Repository:** https://github.com/gregjemuel/ev-charging-project
**Final release tag:** v1.0 [add the commit hash after tagging]

This README takes you through our project in the order we completed it. We explain our approach, the steps we followed, and what we found so that you can understand the work from one document. The figures included here come from the notebooks in `notebooks/`.

---

## 1. Table of contents

1. Project summary
2. Team and contributions
3. The dataset (including why it is synthetic)
4. Repository structure
5. Installation and how to reproduce the analysis
6. Week 1: problem definition, data and GitHub setup
7. Week 2: inspecting and profiling the data
8. Week 3: cleaning and answering the research questions
9. Week 4: visualisations
10. Key findings
11. Limitations
12. Recommendations
13. Week 5: reproducibility, report and presentation
14. Submission details

---

## 2. Project summary

**Problem.** As electric vehicles become more common, charging network operators need to understand where and when demand is highest, as well as how charging sessions are priced. In this project, we investigate EV charging sessions across five Kenyan cities.

**Target users.** Charging network operators, city and utility planners, and drivers and fleet managers.

**Overall objective.** We aim to analyse EV charging sessions across five Kenyan cities to understand when and where demand is highest, and how session duration and cost vary.

**Specific objectives**
1. Identify the stations, cities and times of day with the most charging sessions.
2. Compare session duration and energy use across vehicle types and station types.
3. Examine how charging cost relates to energy supplied and connector type.

**Research questions**
1. Which cities and station types have the most charging sessions?
2. At what hours and on which day types is charging busiest?
3. Which station types have the longest sessions?
4. How does cost change with the energy supplied (kWh)?
5. Which vehicle types use fast chargers most?

**Tools.** We used Python, Pandas and Matplotlib in Jupyter notebooks through VS Code, and GitHub for version control. We did not use machine learning in this project.

---

## 3. Team and contributions

| Name | Admission no. | Role | Contribution |
|------|---------------|------|--------------|
| Greg Jemuel Muriuki | 202609022 | Group leader | [e.g. repository setup, Weeks 1 to 3 notebooks, README] |
| Clere Wanjiku | 202614190 | [role] | [what this member did, with file names] |
| Divine Kimberly Pendo | 202608166 | [role] | [what this member did, with file names] |
| Lelo Halkano | 202606066 | [role] | [what this member did, with file names] |
| Sean Noel | 202616738 | [role] | [what this member did, with file names] |
| Ronny Munyasia | 202607593 | [role] | [what this member did, with file names] |

We can view each member's contributions under **Commits** on GitHub. As a group, we should each be able to explain at least one section of the code, one result, and the work we personally contributed.

---

## 4. The dataset

### 4.1 Synthetic data and use of AI

The dataset we used is **synthetic**, meaning that every row was simulated. It does not describe actual drivers, vehicles, or charging stations. Our project brief asks us to use real public data where possible, but it allows synthetic data when it has been approved, clearly labelled, and its assumptions are explained. We have described those assumptions below. [Add the date when the lecturer approved the use of synthetic data.]

We used Claude (an AI assistant by Anthropic) only to help generate the synthetic dataset. It was not used to write our code, carry out the analysis, interpret the results, or prepare this README. We carried out and reviewed the project work ourselves. Since the data is simulated, the patterns we identify reflect the assumptions used to generate it and must **not** be treated as evidence of real-world charging behaviour.

### 4.2 Source information

| Item | Detail |
|------|--------|
| Name | EV Charging Sessions (synthetic) |
| Creator | Generated with `data/generate_ev_dataset.py` (random seed 2026) |
| Licence | Created for this course project; not published as open data |
| Collection period | 1 January to 30 June 2026 (simulated) |
| Raw file | `data/raw/ev_charging_sessions_raw.csv`, 18,090 rows x 14 columns |
| Cleaned file | `data/processed/ev_charging_sessions_clean.csv`, 18,000 rows x 15 columns |
| Original dataset unchanged | Yes, all cleaning was done on a copy |

### 4.3 What was simulated (generation assumptions)

- 48 stations in five cities: Nairobi 28, Mombasa 7, Kisumu 4, Nakuru 5 and Eldoret 4. Nairobi stations were made more popular.
- Six station types: Shopping Mall, Fuel Station, Office Park, Residential Estate, Highway Stop and Transport Hub.
- Four vehicle types: Electric Motorbike, Electric Car, Electric Van and Electric Bus. The vehicle mix depends on the station type.
- Connector types: Type 2 (standard AC) and the fast chargers CCS2, CHAdeMO and GB/T. Motorbikes can only use Type 2, and buses only use fast chargers.
- Sessions grow by about 60% from January to June, with fewer sessions on weekends and public holidays.
- Hour of day depends on the station type, for example offices peak in the morning and residential sites in the evening.
- Energy per session depends on the vehicle (motorbikes about 2.6 kWh, cars about 22 kWh, vans about 32 kWh, buses about 85 kWh).
- Duration comes from the energy and the charger and vehicle power limit, with extra plugged-in time at residential and office sites. Durations are capped at 720 minutes (12 hours).
- Prices are about KES 28 to 38 per kWh for standard charging and KES 46 to 60 for fast charging, plus 10% between 18:00 and 21:59.
- Public holidays used: 1 Jan, 20 Mar, 3 Apr, 6 Apr, 1 May and 1 Jun 2026 (approximate).
- The raw file was deliberately given realistic data-quality problems (missing values, 90 duplicate rows, inconsistent category text, a few impossible values and outliers) so that the audit and cleaning steps are meaningful.

### 4.4 Columns

The full data dictionary is in `docs/data_dictionary.md`. In short: `session_id`, `start_time`, `end_time`, `station_id`, `city`, `location`, `station_type`, `vehicle_type`, `connector_type`, `energy_kwh`, `duration_min`, `cost_kes`, `day_type` and `payment_method`. The cleaned file adds `energy_outlier`, and the notebooks create helper columns such as `hour` and `fast_charger`.

---

## 5. Repository structure

```
ev-charging-project
├── data
│   ├── raw                      original dataset (never edited)
│   ├── processed                cleaned dataset
│   └── generate_ev_dataset.py   script that creates the synthetic data
├── docs
│   ├── data_dictionary.md
│   ├── quality_audit.md
│   └── cleaning_log.md
├── notebooks
│   ├── 01_foundations.ipynb
│   ├── 02_exploration.ipynb
│   ├── 03_cleaning_analysis.ipynb
│   └── 04_visualization.ipynb
├── presentation                 final slides
├── report
│   ├── proposal.md
│   ├── findings_summary.md
│   └── final_report.pdf
├── visuals                      row and column proof, exported charts (PNG)
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 6. Installation and how to reproduce

1. Install Python 3 and Git, then open a terminal.
2. Clone our repository:
   ```
   git clone https://github.com/gregjemuel/ev-charging-project.git
   cd ev-charging-project
   ```
3. Install the packages:
   ```
   pip install -r requirements.txt
   ```
   (`pandas`, `matplotlib`, `ipykernel`)
4. Open the folder in VS Code with the Jupyter extension.
5. Run the notebooks **in the order below**. For each notebook, select **Restart, then Run All**:
   1. `notebooks/01_foundations.ipynb`
   2. `notebooks/02_exploration.ipynb`
   3. `notebooks/03_cleaning_analysis.ipynb` (creates `data/processed/ev_charging_sessions_clean.csv`)
   4. `notebooks/04_visualization.ipynb` (reads the cleaned file and saves charts to `visuals/`)
6. We use relative paths in the notebooks, so you can run the project from any folder.
7. Optional: if you want to regenerate the raw dataset, run `python data/generate_ev_dataset.py`.

---

## 7. Week 1: problem definition, data and GitHub setup

**What was done**
- Chose project 02 and wrote the proposal (`report/proposal.md`): problem, target users, one overall objective, three specific objectives and five research questions.
- Documented the dataset source, licence, collection period and limitations (section 4 above).
- Created this GitHub repository with the required folders, a `.gitignore` and a `requirements.txt`.
- Wrote `01_foundations.ipynb`, which uses each beginner concept on EV data:
  - a **variable** (`total_stations = 48`)
  - a **list** (`cities`)
  - a **dictionary** (`stations_per_city`)
  - a **loop** that prints each city's station count
  - a **conditional** that checks the 15,000-row requirement
  - two **functions**: `average_energy(vehicle)` returns the mean energy for a vehicle type, and `meets_requirement(data)` checks the row and column minimums
- Proved the size requirement with `df.shape`, `df.columns` and `df.head()`: **18,090 rows and 14 columns**, above the minimum of 15,000 rows and 10 columns. The screenshot is `visuals/row_column_proof.png`.

---

## 8. Week 2: inspecting and profiling the data

Notebook: `notebooks/02_exploration.ipynb`. We inspected the raw file without making any changes to it.

**Inspection:** `head(10)`, `tail(5)`, `shape`, `info()`, `dtypes` and `describe(include="all")`.

**Reusable functions**
- `validate_columns(data, expected)` checks that all 14 expected columns are present.
- `summarize_missingness(data)` returns the count and percentage of missing values for every column, sorted with the most missing first.

**Quality checks and findings**

| Check | Finding |
|-------|---------|
| Missing values | 5 columns have empty cells: `payment_method` (the most, about 2%), `cost_kes`, `connector_type`, `duration_min` and `location` |
| Duplicates | 90 exact duplicate rows |
| Invalid values | 6 negative `energy_kwh` values; 5 sessions with `cost_kes` equal to 0 |
| Outliers | Some energy values are far above the normal range for their vehicle type |
| Inconsistent categories | The same category appears in several forms (capitals, extra spaces) in `vehicle_type`, `station_type` and `city` |
| Date parsing | `start_time` and `end_time` were read as dates; sessions run from January to June 2026 [confirm: no unreadable dates, no session ends before it starts] |

The full table is in `docs/quality_audit.md`.

**Five initial observations**
1. The raw dataset has 18,090 rows and 14 columns.
2. Five columns have missing values, with `payment_method` the highest.
3. 90 rows are exact duplicates.
4. Sessions run from 1 January 2026 to the end of June 2026.
5. [Add your own observation, for example that buses use far more energy per session than motorbikes.]

---

## 9. Week 3: cleaning and answering the research questions

Notebook: `notebooks/03_cleaning_analysis.ipynb`. We cleaned a copy of the raw dataset (`df = raw.copy()`). This allowed us to keep the original file unchanged and makes it possible to reproduce our work.

### 9.1 Cleaning decisions (also in `docs/cleaning_log.md`)

| # | Issue | Treatment | Reason |
|---|-------|-----------|--------|
| 1 | 90 duplicate rows | Dropped | The same session was recorded twice |
| 2 | Inconsistent category text | Stripped spaces and standardised capitals | The same category was being counted separately |
| 3 | Dates stored as text | Converted to datetime | Needed for hour and date analysis |
| 4 | Negative energy (6) and zero cost (5) | Set to missing | Impossible values, and the true number cannot be known |
| 5 | Missing `payment_method` and `connector_type` | Filled with "Unknown" | Keeps the row without inventing a value |
| 6 | Missing `location` | Recovered from `station_id` | Each station has exactly one location |
| 7 | Missing `duration_min` | Recalculated from start and end time | Both times are known |
| 8 | Missing `cost_kes` | Left missing | Inventing prices would be fabricating data |
| 9 | Energy outliers (79 flagged) | Flagged in `energy_outlier` and kept | Some may be real, and the data alone cannot tell which are errors |

Outliers were flagged within each vehicle type, because an energy value is only large relative to its vehicle type (a 150 kWh session is normal for a bus but not for a car).

### 9.2 Before and after

| | Before (raw) | After (cleaned) |
|---|---|---|
| Rows | 18,090 | 18,000 |
| Columns | 14 | 15 (adds `energy_outlier`) |
| Duplicate rows | 90 | 0 |

The cleaned dataset (`data/processed/ev_charging_sessions_clean.csv`) still meets the requirement of at least 15,000 rows and 10 useful columns.

### 9.3 The five research questions

All the figures below describe only the synthetic dataset we generated and analysed.

**Q1. Which cities and station types have the most sessions?**
Nairobi has the most sessions by far, about 13,450 (roughly 75% of all sessions). Office Park is the busiest station type with about 5,300 sessions, followed by Shopping Mall. Nairobi has 28 of the 48 stations, so part of its lead reflects station count.

**Q2. At what hours and on which day types is charging busiest?**
The busiest hour is 19:00 (about 1,340 sessions) and the quietest is 01:00 (about 320). There are also peaks around 08:00 and 13:00. Weekdays have the most sessions in total, and also per day: about 106 per weekday, 87 per weekend day and 70 per public holiday (only 6 holiday days).

**Q3. Which station types have the longest sessions?**
Residential Estates are longest on average (about 242 minutes), then Office Parks (about 220). Transport Hubs, Fuel Stations and Highway Stops are shortest at around 120 to 130 minutes. At Fuel Stations and Highway Stops the mean is far above the median because a few very long sessions pull the average up. Every station type has the same maximum of 720 minutes, which is the cap set in the generator.

**Q4. How does cost change with the energy supplied?**
Cost and energy are strongly and positively correlated (about 0.94). Fast-charger connectors (CCS2, CHAdeMO and GB/T) cost about 53 to 56 KES per kWh against about 34 KES for Type 2, roughly 60% more per kWh. Rows with missing cost or energy were excluded from this calculation.

**Q5. Which vehicle types use fast chargers most?**
Cars have the most fast-charger sessions in number (about 2,980) because they are the most common vehicle. As a share of their own sessions, buses use fast chargers most (100%), then vans (about 46%) and cars (about 22%). Motorbikes never use them, which is built into the generator's rules.

---

## 10. Week 4: visualisations

Notebook: `notebooks/04_visualization.ipynb`, reading the cleaned file. We export our charts as PNG files to `visuals/`. Each chart should include a title, labelled axes with units, a caption, and three to four sentences explaining what it shows in the notebook.

| # | Chart type | What it shows | File |
|---|------------|---------------|------|
| 1 | Comparison bar chart | [e.g. sessions by city or station type] | `visuals/[file name].png` |
| 2 | Time-series line chart | [e.g. sessions per week or month] | `visuals/[file name].png` |
| 3 | Histogram | [e.g. distribution of session duration or energy] | `visuals/[file name].png` |
| 4 | Category-share chart | [e.g. vehicle type share] | `visuals/[file name].png` |
| 5 | Additional chart | [e.g. scatter of energy against cost] | `visuals/[file name].png` |

The one-page findings summary is `report/findings_summary.md`.

---

## 11. Key findings

1. Charging demand in this dataset is concentrated in Nairobi (about 75% of sessions) and at Office Parks and Shopping Malls.
2. Demand peaks at 08:00, 13:00 and 19:00, and weekdays are busier per day than weekends or public holidays.
3. Residential and office sites have the longest sessions, while fuel stations and highway stops have short ones.
4. Cost follows energy closely, and fast charging costs about 60% more per kWh than standard Type 2 charging.
5. Buses and vans depend heavily on fast chargers, while motorbikes use only standard charging.

---

## 12. Limitations

- **The data is synthetic.** Every pattern comes from the generator's assumptions and is not real-world evidence, so findings cannot be generalised to real charging networks.
- Prices, vehicle mix, growth and time-of-day patterns are assumed values.
- Session durations are capped at 12 hours by the generator, so 720 minutes is an artificial maximum.
- Motorbikes can only use standard chargers and buses only fast chargers by design.
- Nairobi's high share partly reflects its larger number of stations.
- Public holidays rest on only 6 days.
- Outliers were flagged but kept, so cost and energy statistics include them.

---

## 13. Recommendations

[Write at least two practical recommendations that follow from your findings, for example:]
1. Operators should [add fast chargers where buses and vans charge] because [evidence from Q5].
2. Operators and planners should [expect and plan for evening and morning peaks] because [evidence from Q2].

---

## 14. Week 5: reproducibility, report and presentation

- We restarted each notebook and ran it from beginning to end to check that it worked without errors.
- Final report: `report/final_report.pdf` [add: 5 to 7 pages].
- Presentation: `presentation/[file name]` [add: 6 to 8 slides].
- Final release tagged **v1.0**.

---

## 15. Submission details

| Item | Detail |
|------|--------|
| Group name | [add] |
| Project number | 02 |
| Repository URL | https://github.com/gregjemuel/ev-charging-project |
| Final commit hash | [add after tagging v1.0] |
| Lecturer approval of synthetic data | [add date] |