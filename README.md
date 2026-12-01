# Future Data Lab: EV Charging Patterns in Kenya

**Course:** DSA 1080A Programming for Data Science
**Project:** 02, Electric Mobility and Charging Patterns

## Team
| Name | Admission no. | Role |
|------|---------------|------|
| Greg Jemuel Muriuki | 202609022 | Group leader |
| Clere Wanjiku | 202614190 | Member |
| Divine Kimberly Pendo | 202608166 | Member |
| Lelo Halkano | 202606066 | Member |
| Sean Noel | 202616738 | Member |
| Ronny Munyasia | 202607593 | Member |

## Dataset
This project uses a SYNTHETIC dataset of 18,090 EV charging sessions (14 columns), simulated for teaching. It is not real-world data. Source: generated with `generate_ev_dataset.py`. Period: 1 January to 30 June 2026. Lecturer approval: [pending / date approved].

## Overall objective
To analyse EV charging sessions across five Kenyan cities to understand when and where charging demand is highest and how session length and cost vary.

## Specific objectives
1. Identify the stations, cities and times of day with the most charging sessions.
2. Compare session duration and energy use across vehicle types and station types.
3. Examine how charging cost relates to energy supplied and connector type.

## Research questions
1. Which cities and station types have the most charging sessions?
2. At what hours and on which day types is charging busiest?
3. Which station types have the longest sessions?
4. How does cost change with the energy supplied (kWh)?
5. Which vehicle types use fast chargers most?

## Folder structure
- data/raw: original dataset
- notebooks: 01_foundations.ipynb and later notebooks
- visuals: charts and screenshots
- report: proposal and final report
## Progress
- **Week 1:** proposal, dataset source information, foundations notebook, row and column proof
- **Week 2:** `notebooks/02_exploration.ipynb`, `docs/data_dictionary.md`, `docs/quality_audit.md`

## Installation Requirements

To run this project, ensure that Python 3.12 or a compatible version is installed on your computer.

### Required Python Libraries

The project uses the following libraries:

- pandas
- matplotlib
- numpy
- jupyter

### Installing the Libraries

Open the terminal in VS Code and run:

```bash
python -m pip install pandas matplotlib numpy jupyter

## How to Run the Project

The project contains four Jupyter notebooks that should be executed in the following order:

1. `01_foundations.ipynb` – Introduces the dataset and Python fundamentals.
2. `02_exploration.ipynb` – Explores the electric vehicle charging dataset.
3. `03_cleaning_analysis.ipynb` – Performs data cleaning and analysis.
4. `04_visualization.ipynb` – Presents the findings using visualisations.

### Execution Steps

1. Download or clone the project repository from GitHub.
2. Open the extracted project folder in Visual Studio Code.
3. Open the `notebooks` folder.
4. Open the notebooks in the order listed above.
5. Select the Python 3.12 kernel.
6. Run the notebook cells from beginning to end.
7. Ensure that the required dataset files are available in the `data` folder.

**Note:** All four notebooks were tested using the Restart Kernel and Run All Cells command, and executed successfully.

## Project Progress

### Week 1: Project Foundation
- Introduced the electric mobility and charging patterns research topic.
- Established the project objectives and research questions.
- Identified the dataset requirements and project structure.

### Week 2: Dataset Preparation
- Generated the electric vehicle charging dataset.
- Examined the dataset structure, variables and data quality.
- Established the initial data exploration process.

### Week 3: Data Exploration and Cleaning
- Explored charging patterns across cities, station types and time periods.
- Identified missing values, duplicate records and invalid energy values.
- Performed data cleaning and prepared the dataset for analysis.

### Week 4: Data Analysis and Visualization
- Conducted analysis to address the research questions.
- Examined relationships between charging energy, cost, duration and vehicle types.
- Developed visualizations to communicate the findings.

### Week 5: Project Finalization
- Executed and tested all four Jupyter notebooks.
- Verified that all notebooks ran successfully after restarting their kernels.
- Finalized project documentation.
- Working on the final project report and presentation.
- Updating and organizing the Github Repository for final submission.

## Key Project Findings

The analysis of the electric vehicle charging dataset produced the following findings:

1. **Charging sessions by city:** Nairobi recorded the highest number of charging sessions, with 13,453 sessions, followed by Mombasa with 2,466.

2. **Station types:** Office Parks recorded the highest number of sessions (5,294), followed by Shopping Malls (4,407).

3. **Charging hours:** 7:00 PM was the busiest charging hour, recording 1,338 sessions. The lowest activity was recorded at 1:00 AM, with 319 sessions.

4. **Charging duration:** Residential Estate stations recorded the longest average charging duration, at approximately 242 minutes.

5. **Energy and cost:** Energy supplied and charging cost showed a strong positive correlation (approximately 0.854).

6. **Fast charging by vehicle type:** Buses recorded the highest use of fast-charging connectors in the dataset, followed by vans and cars.

These findings describe the simulated dataset and should not be interpreted as measurements of actual electric vehicle charging activity in Kenya.

## Dataset Source and Provenance

The project uses a synthetic electric vehicle charging dataset generated specifically for this academic project.

The dataset was generated using Python and the `generate_ev_dataset.py` script, with a random seed of 2026. It covers a simulated period from 1 January to 30 June 2026.

The raw dataset contains 18,090 records and 14 columns, representing charging sessions across different cities, stations, vehicle types and charging connectors.

The dataset includes information such as:
- Charging start and end times.
- City and station type.
- Vehicle and connector types.
- Energy supplied (kWh).
- Charging duration.
- Charging cost.
- Payment method and day type.

**Dataset approval:** Lecturer approval is to be confirmed with the group leader.

**Important:** This is simulated data, not actual records collected from Kenyan charging stations. Findings should therefore be interpreted within the context of the simulation.

## Project Limitations

The project has several limitations:

1. **Synthetic data:** The dataset is simulated and may not accurately represent actual electric vehicle charging behaviour in Kenya.
2. **Geographical representation:** The distribution of charging stations across cities is simulated and may influence the number of recorded sessions.
3. **Time period:** The dataset covers only six simulated months, from January to June 2026.
4. **Charging duration:** Recorded duration represents the time connected to a charging station and may not represent the actual time spent actively charging.
5. **Outliers and missing values:** Some missing values and unusual energy observations remain in the cleaned dataset and may influence certain analyses.

## Recommendations

Based on the analysis, the following recommendations are proposed:

1. Conduct further research using actual electric vehicle charging station data in Kenya.
2. Improve the availability and distribution of charging infrastructure across different locations.
3. Consider charging demand during peak hours when planning station capacity.
4. Investigate pricing differences across charging connector types.
5. Collect more detailed information about charging behaviour to support future electric mobility planning.

## Conclusion

The project demonstrates how Python, Pandas and Matplotlib can be used to explore, clean, analyse and visualize electric vehicle charging data. It provides insights into simulated charging patterns, energy consumption, charging costs and vehicle preferences while highlighting the importance of reliable data for informed decision-making.