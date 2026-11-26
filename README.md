# Weather Data Analysis (2012) | Python

Exploratory analysis of one year of hourly weather observations using Python (pandas, matplotlib, seaborn).

## Table of Contents

- [Project Overview](#project-overview)
- [Data Cleaning](#data-cleaning)
- [Analysis Scope](#analysis-scope)
- [Exploratory Data Analysis](#exploratory-data-analysis)
- [Key Findings](#key-findings)
- [Recommendations](#recommendations)
- [Limitations](#limitations)
- [References](#references)

## Project Overview

This project analyses a dataset of hourly weather readings recorded throughout 2012. The goal is to understand how temperature, humidity, wind, visibility and pressure behave over the year and how they relate to each other and to the type of weather recorded.

**Tools used:** Python, pandas, matplotlib, seaborn, Jupyter Notebook

**Dataset summary**

| Item | Detail |
|---|---|
| File | `Weather_Data.csv` |
| Rows | 8,784 (one per hour) |
| Columns | 8 |
| Period | January to December 2012 |

**Columns**

| Column | Description |
|---|---|
| `datetime` | Date and time of the reading |
| `temp` | Temperature (C) |
| `dew_point` | Dew point temperature (C) |
| `humidity` | Relative humidity (%) |
| `wind_speed` | Wind speed (km/h) |
| `visibility` | Visibility (km) |
| `pressure` | Atmospheric pressure (kPa) |
| `weather` | Weather condition description |

## Data Cleaning

Cleaning was done in the notebook `weather_analysis.ipynb` before any analysis.

1. **Renamed columns** to shorter and consistent names (e.g. `Rel Hum_%` to `humidity`).
2. **Converted `datetime`** from text to a proper datetime type with `pd.to_datetime()`.
3. **Checked data quality:** there were 0 missing values and 0 duplicate rows, so no rows needed to be removed.
4. **Created new columns** to support the analysis:
   - `month` and `hour` extracted from `datetime`
   - `main_weather`, the first condition in the `weather` text 
   - `season`, assigned from the month (Winter: Dec to Feb, Spring: Mar to May, Summer: Jun to Aug, Autumn: Sep to Nov)

```python
df["datetime"] = pd.to_datetime(df["datetime"])
df["month"] = df["datetime"].dt.month
df["main_weather"] = df["weather"].str.split(",").str[0]
```

## Analysis Scope

The analysis aims to answer these questions:

1. How does temperature change across the months and seasons?
2. Which weather variables are related to each other?
3. What are the most common weather conditions?
4. Which conditions reduce visibility the most?
5. When were the temperature extremes?

## Exploratory Data Analysis

### 1. Average temperature by month

<img width="820" height="654" alt="1_monthly_temp" src="https://github.com/user-attachments/assets/6c584215-dee8-4737-b4f2-906ac9250d0e" />

Temperature rises steadily from winter into mid-summer and falls again through autumn.

### 2. Correlation between weather variables

<img width="820" height="681" alt="2_correlation" src="https://github.com/user-attachments/assets/32a4662a-24a1-41e9-8787-47063ccdf89d" />

Temperature and dew point show a very strong positive relationship.

### 3. Most common weather conditions

<img width="820" height="556" alt="3_weather_conditions" src="https://github.com/user-attachments/assets/8a8ac039-910a-460d-a0f5-de7888cbb4fa" />

Most common weather conditions are Mostly Clear and Mostly Cloudy

### 4. Temperature by season

<img width="820" height="598" alt="4_season_boxplot" src="https://github.com/user-attachments/assets/6dc02638-e71f-4fae-b6cf-655733d9a0b3" />

The box plot shows the distribution of temperatures across four seasons. *Summer* has the highest median temperature while *Winter* had the lowest temperature. *Spring* and *Autumn* showed wider variation in temperatures with outliers indicating usually cold and warm days

### 5. Distribution of temperature

<img width="820" height="606" alt="5_temp_distribution" src="https://github.com/user-attachments/assets/19777e75-882d-4a1a-b6b1-c178523f4567" />

The histogram shows the distribution of recorded temperatures with the KDE curve highlighting the underlying pattern. The distribution appears bimodal, with peaks around 0 degrees Celsius and 20 degrees Celsius which suggesting two distinct clusters of temperature observations. This may reflect seasonal temperature differences within the dataset 

### Example analysis code

```python
# Average temperature per season
df.groupby("season")["temp"].mean().round(1)

# Worst visibility by weather condition
df.groupby("main_weather")["visibility"].mean().sort_values().head(3).round(1)

# Correlation between temperature and dew point
df["temp"].corr(df["dew_point"])
```

## Key Findings

- **Seasonal temperatures:** Average temperature was -5.0°C in winter, 8.8°C in spring, 21.8°C in summer and 9.5°C in autumn.
- **Monthly range:** Monthly averages ran from about -7.4°C in January to 22.8°C in July.
- **Extremes:** The hottest reading was 33.0°C on 21 June 2012 at 15:00, and the coldest was -23.3°C on 15 January 2012 at 08:00.
- **Temperature and dew point** are strongly correlated (correlation of 0.93).
- **Common conditions:** "Mainly Clear" (2,106 hours) and "Mostly Cloudy" (2,069 hours) were the most frequent conditions.
- **Visibility:** Freezing Fog (0.6 km) and Moderate Snow (0.7 km) had the lowest average visibility.

## Recommendations

- Use the seasonal and monthly patterns as a baseline when planning anything weather-sensitive like transport or outdoor events, with extra caution in the winter months.
- Treat fog and snow conditions as the main visibility risk, as they cut average visibility to under 1 km.


## Limitations

- The data covers **one year** only, so year-to-year variation cannot be assessed.
- Seasons are defined using **Northern Hemisphere** months, based on the temperature pattern in the data.
- The dataset does not state the exact location or source of the readings.
- Correlation does not show cause (e.g. the link between temperature and dew point).
- The `weather` column was simplified to its first condition, so combined conditions are counted under the first one only.

## References

- Dataset: [`Weather_Data.csv`](https://drive.google.com/file/d/1dbub_cLbxL0aWz18JrZ6Op9dBGAiEP0X/view)
- [Pandas documentation](https://pandas.pydata.org/docs/)
- [Seaborn documentation](https://seaborn.pydata.org/)
- [Matplotlib documentation](https://matplotlib.org/stable/)
