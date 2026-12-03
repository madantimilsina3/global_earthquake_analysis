
# Echoes of the Moving Earth Over Thirty Days

### An Exploratory Data Analysis of Global Earthquake Activity

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)](https://plotly.com/python/)

[Project Notebook](Madan_Timilsina_final_project.ipynb) | [Final Report](Madan_Timilsina_final_project_report.pdf) | [Presentation](Echoes%20of%20the%20Moving%20Earth%20Over%20Thirty%20Days.pptx) | [HTML Notebook](Madan_Timilsina_final_project.html)

---

## Project Overview

Are strong earthquakes spread evenly across the world, or are they concentrated in particular geographical regions and periods of time?

This project explores global earthquake activity using data obtained from the United States Geological Survey (USGS). Starting with 9,546 seismic event records, I performed data cleaning, feature engineering, exploratory data analysis, statistical analysis, and visualization to uncover meaningful patterns in global earthquake activity.

The primary analysis focuses on 191 earthquakes with a magnitude of 5.0 or above recorded between October 23 and November 21, 2026. The project also extends beyond the main research question by examining earthquake measurement methods and review status across the complete cleaned dataset.

## Research Question

> Where do strong earthquakes occur around the world, and how are they distributed across regions, over time, and by depth within a 30-day period?

### Supporting Research Questions

- Which geographical regions experience the most earthquakes of magnitude 5.0 or above?
- Are earthquakes distributed evenly throughout the observation period or concentrated on particular dates?
- At what depths do earthquakes occur, and how does this differ across regions?
- Is there a relationship between earthquake depth and magnitude?
- How are earthquakes distributed across different magnitude groups and hemispheres?

## Dataset Overview

| Attribute | Description |
|---|---|
| Data Source | United States Geological Survey (USGS) |
| Dataset | All Earthquakes – Past 30 Days |
| Observation Period | October 23 – November 21, 2026 |
| Download Date | November 21, 2026 |
| Original Records | 9,546 |
| Original Columns | 22 |
| Cleaned Earthquake Records | 8,764 |
| Records for Main Analysis | 191 |
| Magnitude Threshold | 5.0 or above |

**Dataset Source:** [USGS Earthquake Data](https://earthquake.usgs.gov/earthquakes/feed/v1.0/csv.php)

The original dataset contains information about earthquake magnitude, depth, geographical coordinates, occurrence time, seismic station count, magnitude measurement methods, angular gap, and review status.

The USGS earthquake feed is continuously updated. The `all_month.csv` file included in this repository preserves the original dataset used in this research.

---

## Methodology

### 1. Data Cleaning and Preparation

The original dataset was cleaned and transformed to ensure consistency and relevance to the research question.

| Data Cleaning Stage | Remaining Records |
|---|---:|
| Original seismic event dataset | 9,546 |
| Removed 333 non-earthquake events | 9,213 |
| Removed 449 incomplete records | 8,764 |
| Selected earthquakes of magnitude 5.0 or above | 191 |

Additional data cleaning procedures included:

- Identifying and removing missing values.
- Checking for duplicate records and event IDs.
- Validating geographical coordinates, magnitudes, depths, and dates.
- Converting timestamps into datetime format.
- Standardizing column names and text values.
- Converting relevant variables into categorical data types.
- Removing 11 unnecessary columns.
- Resetting the DataFrame index.

No duplicate records or invalid values were identified during the validation process. None of the removed incomplete records had a magnitude of 5.0 or above.

### 2. Feature Engineering

Several new variables were created to make the dataset more meaningful and easier to analyze.

| Feature | Description |
|---|---|
| `region` | Groups related geographical locations into broader regions. |
| `magnitude_group` | Categorizes earthquakes into magnitude ranges. |
| `depth_group` | Classifies earthquakes according to their depth. |
| `north_south` | Identifies the Northern or Southern Hemisphere. |
| `east_west` | Identifies the Eastern or Western Hemisphere. |
| `date` | Extracts the occurrence date from UTC timestamps. |

#### Magnitude Classification

- 5.0 to below 6.0
- 6.0 and above

#### Depth Classification

- Below 70 km
- 70 to below 300 km
- 300 km and deeper

### 3. Exploratory Data Analysis

The following analytical techniques were used to identify patterns and relationships within the dataset:

- Descriptive statistics
- Frequency distributions
- Percentage distributions
- Regional comparisons
- Daily time-series analysis
- Pearson correlation analysis
- Interquartile Range (IQR) method for outlier detection
- Geographical analysis

The IQR method identified 23 unusual earthquake depth records. These records were retained because unusual earthquake depths do not necessarily indicate incorrect data, and all 23 records had reviewed status.

---

## Key Findings

### 1. Earthquake Activity Is Geographically Concentrated

Strong earthquakes were not evenly distributed across the world. Vanuatu recorded the highest number of M5+ earthquakes during the observation period.

| Location Group | Number of M5+ Earthquakes |
|---|---:|
| Vanuatu | 48 |
| Indonesia area | 18 |
| Japan area | 17 |
| Papua New Guinea | 10 |
| Philippines | 9 |

Vanuatu alone accounted for approximately 25% of all M5+ earthquakes, while the five most active location groups accounted for 53.4% of the total.

The geographical distribution also revealed a noticeable concentration of earthquakes around the Pacific Ring of Fire, particularly in the western Pacific region.

### 2. A Single Region Can Influence Global Earthquake Activity

The average daily earthquake count was approximately 6.37 events.

However, earthquake activity varied considerably throughout the observation period.

- Highest daily count: 27 earthquakes
- Lowest daily count: 0 earthquakes
- Most active date: October 24, 2026

Further investigation revealed that 22 of the 27 earthquakes recorded on October 24 occurred in Vanuatu alone.

This accounted for approximately 81% of global M5+ earthquake activity on that particular day.

> An increase in global earthquake activity does not necessarily mean that earthquake activity is increasing everywhere. A single geographical region can significantly influence global statistics.

### 3. Most Earthquakes Occurred at Shallow Depths

| Depth Category | Number of Earthquakes |
|---|---:|
| Below 70 km | 150 |
| 70 to below 300 km | 29 |
| 300 km and deeper | 12 |
| **Total** | **191** |

Approximately 79% of the analyzed earthquakes occurred at depths below 70 km.

Although the Fiji area recorded only five M5+ earthquakes, it contained the three deepest earthquakes in the dataset. The deepest earthquake occurred at approximately 642 km.

### 4. Earthquake Depth Has a Weak Relationship With Magnitude

The Pearson correlation coefficient between earthquake depth and magnitude was approximately **0.14**, indicating a weak positive linear relationship.

The two largest earthquakes recorded during the observation period had a magnitude of 6.8 but occurred at considerably different depths.

| Location | Magnitude | Approximate Depth |
|---|---:|---:|
| Vanuatu | 6.8 | 16 km |
| Timor Leste | 6.8 | 132 km |

This suggests that earthquake depth alone is not sufficient to determine how strong an earthquake will be.

### 5. Most M5+ Earthquakes Were Below Magnitude 6.0

| Magnitude Group | Number of Earthquakes |
|---|---:|
| 5.0 to below 6.0 | 174 |
| 6.0 and above | 17 |
| **Total** | **191** |

Approximately 91% of the earthquakes included in the main analysis had magnitudes below 6.0.

---

## Data Visualization

Both static and interactive visualizations were developed to communicate the findings effectively.

| Visualization | Purpose |
|---|---|
| Histogram | Understand the distribution of earthquake magnitudes. |
| Horizontal Bar Chart | Compare earthquake activity across geographical regions. |
| Line Chart | Identify changes in daily earthquake frequency. |
| Bar Chart | Examine Vanuatu's contribution to global earthquake activity. |
| Correlation Heatmap | Explore relationships between numerical variables. |
| Interactive Scatter Plot | Examine the relationship between depth and magnitude. |
| Interactive World Map | Explore the geographical distribution of earthquakes. |
| Categorical Bar Charts | Examine review status and magnitude measurement methods. |

Interactive visualizations were created using Plotly, allowing users to explore individual earthquake records and their characteristics.

To explore the interactive visualizations, run the [Jupyter Notebook](Madan_Timilsina_final_project.ipynb) locally or download and open the [HTML Notebook](Madan_Timilsina_final_project.html) in a web browser.

---

## Additional Analysis

Beyond the primary research question, the complete cleaned dataset of 8,764 earthquakes was used to investigate how earthquake records are reviewed and how their magnitudes are measured.

The additional analysis revealed that:

- 7,036 earthquake records had reviewed status.
- 1,728 earthquake records had automatic status.
- All 191 M5+ earthquake records had reviewed status.
- Local magnitude (`ml`) was the most frequently used magnitude measurement method in the cleaned dataset.

This additional analysis helped develop a broader understanding of earthquake data collection and reporting.

## Tools and Technologies

| Technology | Application |
|---|---|
| Python | Programming and data analysis |
| Pandas | Data cleaning, manipulation, and aggregation |
| NumPy | Numerical computing |
| Matplotlib | Static data visualization |
| Seaborn | Statistical data visualization |
| Plotly | Interactive data visualization |
| Jupyter Notebook | Analysis and documentation |
| Git | Version control |
| GitHub | Project hosting and sharing |

## Repository Structure

```
global_earthquake_analysis/
│
├── .gitignore
├── README.md
│
├
├── all_magnitude_cleaned_earthquake_data.csv
├── greater_than_5_magnitude_earthquake.csv
│
├── Madan_Timilsina_final_project.ipynb
├── Madan_Timilsina_final_project.html
├── Madan_Timilsina_final_project_report.pdf
│
└── Echoes of the Moving Earth Over Thirty Days.pptx
```

### File Description

| File | Description |
|---|---|
| `all_month.csv` | Original USGS seismic event dataset. |
| `all_magnitude_cleaned_earthquake_data.csv` | Cleaned earthquake dataset containing all magnitudes. |
| `greater_than_5_magnitude_earthquake.csv` | Filtered dataset containing earthquakes of magnitude 5.0 or above. |
| `Madan_Timilsina_final_project.ipynb` | Complete data analysis and visualization notebook. |
| `Madan_Timilsina_final_project.html` | HTML version of the Jupyter Notebook. |
| `Madan_Timilsina_final_project_report.pdf` | Detailed research report and findings. |
| `Echoes of the Moving Earth Over Thirty Days.pptx` | Final project presentation. |

---

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/madantimilsina3/global_earthquake_analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd global_earthquake_analysis
```

### 3. Install the Required Libraries

```bash
pip install numpy pandas matplotlib seaborn plotly notebook
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Analysis

Open `Madan_Timilsina_final_project.ipynb` and execute the notebook cells from top to bottom.

Make sure the original `all_month.csv` dataset is located in the same directory as the notebook.

---

## Limitations

Although this project identifies several meaningful patterns in global earthquake activity, the analysis has certain limitations:

- The dataset covers only a 30-day observation period.
- The findings cannot be generalized to long-term global earthquake activity.
- The study focuses primarily on earthquake frequency, magnitude, depth, and geographical distribution.
- The dataset does not provide information about human casualties, infrastructure damage, or economic losses.
- Regional groupings represent broader geographical areas rather than precise national boundaries.
- The analysis is exploratory and is not intended to predict future earthquakes.

## Future Research

This project could be extended by:

- Analyzing several years of global earthquake records.
- Investigating long-term geographical and temporal earthquake patterns.
- Examining potential relationships between major earthquakes and aftershock activity.
- Incorporating tectonic plate boundary data.
- Combining earthquake records with population density and infrastructure data to explore potential impacts.

## Conclusion

This project demonstrates how data science can transform thousands of raw scientific records into meaningful and understandable insights.The analysis revealed that strong earthquakes were geographically concentrated, particularly around the western Pacific region. Earthquake activity also varied considerably over time, with a single geographical region contributing significantly to the highest daily global earthquake count. Although shallow earthquakes were more common, earthquake depth showed only a weak linear relationship with magnitude. The overall findings highlight the importance of looking beyond global statistics to understand regional patterns and examining earthquake characteristics independently rather than relying on a single measurement.

---

## Individual Contributions

This was an individual project, and I was responsible for all stages of the research and data analysis. My contributions included:
- Formulating the research question and collecting earthquake data from the USGS.
- Cleaning and validating the dataset, handling missing values, and selecting earthquakes of magnitude 5.0 or above.
- Performing feature engineering to support geographical, temporal, magnitude, and depth analysis.
- Conducting exploratory data analysis, descriptive statistics, correlation analysis, and outlier detection.
- Developing static and interactive visualizations using Matplotlib, Seaborn, and Plotly.
- Extending the analysis beyond the primary research question by examining magnitude measurement methods and earthquake review status.
- Interpreting the results and identifying key findings, limitations, and opportunities for future research.
- Preparing the final Jupyter Notebook, research report, and presentation.
- Organizing, documenting, and publishing the complete project on GitHub using Git.
---

## References

- [United States Geological Survey – Earthquake Data](https://earthquake.usgs.gov/earthquakes/feed/v1.0/csv.php)
- [USGS – All Earthquakes, Past 30 Days](https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_month.csv)
- [Pacific Ring of Fire](https://en.wikipedia.org/wiki/Ring_of_Fire)
- [Pandas Documentation](https://pandas.pydata.org/)
- [Matplotlib Documentation](https://matplotlib.org/)
- [Seaborn Documentation](https://seaborn.pydata.org/)
- [Plotly Documentation](https://plotly.com/python/)
- [Jupyter Notebook](https://jupyter.org/)
