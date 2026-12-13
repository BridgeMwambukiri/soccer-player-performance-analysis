# Soccer Player Performance Analysis

## Project Overview

This project analyzes professional soccer player performance using Python and StatsBomb Open Data.

The goal is to compare players across different performance metrics, identify standout performers, and explore relationships between attacking and passing statistics.

## Dataset

- **Data Source:** [StatsBomb Open Data](https://github.com/statsbomb/open-data)
- **Competition:** 1. Bundesliga
- **Season:** 2023/2024
- **Matches Analyzed:** 34

**Dataset Limitation:** This project analyzes 34 available matches, not the entire 306-match Bundesliga season. Results should be interpreted as findings from this sample.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Requests

## Performance Metrics

The analysis focuses on the following statistics:

| Metric | Description |
|---|---|
| Goals | Total goals scored |
| Shots | Total shots attempted |
| Shooting Conversion Rate | Percentage of shots resulting in goals |
| Passes Attempted | Total passes attempted |
| Passes Completed | Successful passes |
| Pass Completion Rate | Percentage of successful passes |
| Key Passes | Passes directly leading to a shot |

I also created an exploratory attacking contributions metric by combining goals and key passes.

## Key Findings

- **Most Goals:** Victor Okoh Boniface with 14 goals.
- **Most Shots:** Victor Okoh Boniface with 81 shots.
- **Highest Shooting Conversion Rate:** Josip Stanišić at 30%, among players with at least 10 shots.
- **Most Key Passes:** Jonas Hofmann with 69 key passes.
- **Highest Pass Completion Rate:** Jonathan Tah at 94.92%, among players with at least 100 attempted passes.

### Statistical Analysis

Two correlations were explored:

- **Goals and Key Passes:** 0.738, indicating a strong positive relationship.
- **Passes Attempted and Pass Completion Rate:** 0.152, indicating a very weak positive relationship.

Correlation does not establish causation. These findings are based on the 34-match sample.

## Visualizations

The project includes visualizations comparing:

1. Top 10 goal scorers
2. Top 10 key passers
3. Goals versus shots
4. Pass completion rates
5. Shooting conversion rates
6. Attacking contributions
7. Top pass completion rates
8. Pass attempts versus pass completion rate

## Skills Demonstrated

Through this project, I gained experience with:

- Collecting data from a public API-style data source using HTTP requests.
- Working with JSON data.
- Cleaning and organizing datasets using Pandas.
- Calculating player performance metrics.
- Handling missing values.
- Creating data visualizations with Matplotlib.
- Performing correlation analysis.
- Communicating findings through data analysis.

## Future Improvements

Potential improvements include:

- Analyzing the complete Bundesliga season.
- Comparing players by position.
- Adding expected goals (xG) and expected assists (xA).
- Adjusting performance metrics based on minutes played.
- Comparing players across different leagues.
- Developing a player performance ranking system.

## Data Attribution

This project uses StatsBomb Open Data. The data is provided by StatsBomb for public research and analysis.

Data source: https://github.com/statsbomb/open-data

