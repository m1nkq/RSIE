# Road Safety in Estonia: Myths vs. Data (2013–2025)

## Authors

- Milena Nikišina
- Ratmir Bezrodnõi

University of Tartu – Introduction to Data Science (2026)

## Motivation

Road traffic accidents are an important public safety issue. People often have assumptions about when and where accidents are more dangerous, but these assumptions may not always match the actual data. By comparing accident frequency and severity across different conditions, we want to find out which patterns are supported by real statistics.

## Project Goal

The main goal of this project is to analyse road accidents involving injuries or fatalities in Estonia from 2013 to 2025, compare the proportions of fatal accidents under different conditions and check whether common assumptions about road safety are supported by the data.

Our analysis focuses on:

- Changes in the proportion of fatal accidents over time.
- Differences between daylight and darkness.
- Differences across weather conditions.
- Regional differences in accident severity.
- Differences between accident types and road characteristics.

We use descriptive statistics, exploratory data analysis (EDA) and data visualisation to identify patterns in road accident data. We also calculate confidence intervals, perform statistical tests and use logistic regression to examine the relationships between weather, lighting, road type and fatal accident outcomes. Our goal is to better understand these relationships rather than predict future accidents.

## Dataset

The dataset was provided by the Estonian Transport Administration (Transpordiamet). The original dataset covers the period from 2011 to 2026.

We selected the period from 2013 to 2025 because geographical data for 2011–2012 were not corrected and the data for 2026 are incomplete.

After filtering and removing duplicates, the prepared dataset contains 19,867 accident records. The main analysis uses 13 selected columns.

## Repository Structure

| File | Description |
|---|---|
| `IDS2026_HW07.ipynb` | Initial project setup, business understanding and exploratory data analysis. |
| `IDS2026_HW10.ipynb` | Data preparation, statistical comparisons and visualisations. |
| `lo_2011_2026.csv` | Original road traffic accident dataset. |
| `README-lo-AA.md` | Official dataset documentation. |
| `README.md` | Project description and instructions. |
| `requirements.txt` | Required Python libraries. |

## Data Preparation

The main data preparation steps include:

- Filtering the dataset to the period 2013–2025.
- Removing duplicate records.
- Converting accident dates to datetime format.
- Checking missing and inconsistent values.
- Selecting relevant columns for analysis.
- Creating the `Year` and `Fatal accident` variables.
- Excluding unknown values from relevant comparisons without removing records from the full dataset.

For the preliminary weather visualisation, only known weather categories with at least 100 recorded accidents are displayed.

## How to Reproduce the Analysis

1. Clone the repository:

   `git clone https://github.com/m1nkq/RSIE.git`

2. Open the project directory:

   `cd RSIE`

3. Install the required Python libraries:

   `pip install -r requirements.txt`

4. Start Jupyter Notebook:

   `jupyter notebook`

5. Open `IDS2026_HW10.ipynb` and run all cells in order.

Make sure that the original CSV file is located in the same directory as the notebook.

## Limitations

The dataset contains only registered road traffic accidents involving injuries or fatalities. It does not include all traffic accidents or information about traffic volume.

Therefore, the results describe differences in accident severity among recorded accidents rather than the actual probability of experiencing an accident under specific conditions.

The observed relationships should not be interpreted as causal relationships. For example, a higher proportion of fatal accidents in darkness does not necessarily mean that darkness itself causes more severe accidents. Other factors, such as road type, speed limits and traffic conditions, may also influence the results.


## Research Methods and Code Locations

The research code is distributed across two Jupyter notebooks. The following tables provide an overview of the methods used in our project and their locations to make the analysis easier to navigate and reproduce.

### Homework 7 – Project Setup and Exploratory Data Analysis

`IDS2026_HW07.ipynb`

| Task | Research method | Description |
|---|---|---|
| 2a–2e | Business understanding | Research objectives, stakeholders, research questions and limitations. |
| 3a | Initial data preparation | Loading the dataset, filtering the study period and removing duplicates. |
| 3b | Data understanding | Analysis of variables, data types, missing values and categorical values. |
| 3c | Exploratory Data Analysis (EDA) | Visualisation of annual accident counts and fatal accident proportions by lighting and weather conditions. |
| 3d | Data quality assessment | Identification of missing values, duplicates, outliers, inconsistent values and potentially unknown accident times. |
| 3e | Dataset suitability assessment | Evaluation of whether the available data supports the research objectives. |

### Homework 10 – Data Preparation, Statistical Analysis and Evaluation

`IDS2026_HW10.ipynb`

| Task | Research method | Description |
|---|---|---|
| 1a–1c | Data preprocessing | Data cleaning, variable selection and creation of the `Year` and `Fatal accident` variables. |
| 1d | Grouped descriptive statistics | Comparison of fatal accident proportions across years, counties and lighting conditions. |
| 2a | Baseline calculation | Calculation of the overall proportion of fatal accidents. |
| 2b–2d | Comparative analysis | Comparison of fatal accident proportions between different groups and against the overall baseline. |
| 3a–3d | Evaluation | Interpretation of results, comparison with the baseline and identification of research limitations. |
| 4a | Data visualisation | Visualisation of annual trends and differences across lighting and weather conditions. |

### Additional Analysis for the Final Project

The following methods are implemented in Homework 10 under the section **Additional Analysis for the Final Project**, located after Task 4.

Since this section does not contain numbered tasks, the code comments and variable names can be used to locate the corresponding analyses.

| Research method | Purpose | Code reference |
|---|---|---|
| 95% binomial confidence intervals | Estimate uncertainty in fatal accident proportions under different lighting conditions. | `binomtest`, `proportion_ci` |
| Chi-square test of independence | Test the association between lighting conditions and fatal accident outcomes. | `chi2_contingency`, `lighting_data` |
| Stratified analysis by road type | Compare lighting conditions within different road types. | `road_lighting` |
| Stratified analysis by speed limit | Compare fatal accident proportions within speed limit categories. | `speed_comparison` |
| Chi-square tests by speed limit | Test lighting differences at 50, 70 and 90 km/h. | `# Test lighting differences within common speed limits` |
| Weather condition analysis | Compare fatal accident proportions across weather categories. | `weather_comparison` |
| Chi-square test for weather | Test the overall association between weather and fatal accident outcomes. | `weather_table` |
| Fisher's exact test | Compare cloudy, rainy and snowy conditions against clear weather. | `fisher_exact` |
| Bonferroni correction | Adjust p-values for multiple pairwise weather comparisons. | `min(p_value * 3, 1)` |
| Multivariable stratified analysis | Examine combinations of weather, lighting and road type. | `combined_summary` |
| Logistic regression | Examine the associations of weather, lighting and road type with fatal accident outcomes simultaneously. | `smf.logit`, `model` |
| Odds ratio analysis | Interpret the estimated associations from logistic regression. | `np.exp(model.params)` |
| Likelihood ratio test | Evaluate whether adding weather improves the logistic regression model. | `model_without_weather`, `weather_lr` |
| Interaction analysis | Test whether pairwise interactions between weather, lighting and road type improve the model. | `interaction_model`, `lr_stat` |
| Geospatial analysis | Visualise accident locations and investigate geographical inconsistencies. | `geopandas`, `outside_points`, `coordinate_counts` |
| Geographical data cleaning | Exclude missing and suspicious coordinates from the map. | `map_data`, `suspicious_coordinates` |
| Final poster visualisations | Generate and export the final map and charts. | `plt.savefig()` |

## How to Reproduce the Research

1. Clone the repository:

   ```bash
   git clone https://github.com/m1nkq/RSIE.git
   cd RSIE
   ```

2. Install the required Python libraries:

   ```bash
   pip install -r requirements.txt
   ```

3. Make sure the following data files are available in the working directory:

   - `lo_2011_2026.csv`
   - `estonia-regions.geojson`

4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `IDS2026_HW07.ipynb` and run all cells to reproduce the initial data exploration and data quality assessment.

6. Open `IDS2026_HW10.ipynb` and run all cells sequentially, including the additional analysis section, to reproduce the statistical analysis, regression models, geographical analysis and final visualisations.

### Main Python Libraries

| Library | Purpose |
|---|---|
| pandas | Data preparation and descriptive statistics |
| NumPy | Numerical calculations |
| Matplotlib | Data visualisation |
| SciPy | Statistical hypothesis testing and confidence intervals |
| Statsmodels | Logistic regression and statistical modelling |
| GeoPandas | Geospatial analysis and mapping |

### Interpretation of Results

The research focuses on the proportion of fatal accidents among registered road traffic accidents involving injuries or fatalities between 2013 and 2025.

The statistical methods are used to identify associations rather than establish causal relationships or predict future accidents. Since traffic volume data is unavailable, the results cannot be interpreted as the absolute risk of experiencing a road accident under specific conditions.
