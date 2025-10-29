# World Progress Analysis

A comprehensive data analysis project exploring global development indicators including population dynamics, fertility rates, life expectancy, child mortality, and poverty trends across countries and regions.

## 📊 Project Overview

This project analyzes key indicators of world progress using multiple datasets to understand global development patterns, demographic transitions, and socio-economic trends from 1800 to 2020. The analysis focuses on population growth, fertility rates, life expectancy, child mortality, and extreme poverty across different countries and regions.

## 🎯 Key Features

### Data Analysis Capabilities
- **Population Analysis**: World population trends from 1800-2020, country-specific population growth rates
- **Demographic Transition**: Fertility rate analysis and correlation with child mortality
- **Health Indicators**: Life expectancy trends and child mortality patterns
- **Poverty Assessment**: Extreme poverty analysis and regional comparisons
- **Geographic Analysis**: Regional breakdowns and country-specific insights

### Analytical Tools
- **Statistical Functions**: Custom functions for year-specific data aggregation
- **Data Visualization**: Interactive plots and charts using Matplotlib
- **Data Processing**: Advanced pandas operations for data cleaning and transformation
- **Regional Analysis**: World region categorization and comparative studies

## 📈 Key Insights

### Global Population Trends
- World population growth analysis from 1800-2020
- Top 50 most populous countries analysis
- Population growth rate calculations for 5-year intervals

### Bangladesh Case Study
- Population growth from 1970-2015 with annual growth rates
- Life expectancy improvement from 1970-2020
- Fertility rate decline from 1980-2020
- Correlation between fertility and child mortality rates

### Regional Analysis
- 6 world regions: America, East Asia Pacific, Europe Central Asia, Middle East North Africa, South Asia, Sub-Saharan Africa
- Regional distribution of top 50 most populous countries
- Poverty concentration by region

### Poverty Analysis
- Global extreme poverty percentage in 2010: **14.25%**
- Top 10 countries by number of people in extreme poverty
- Country-specific poverty timeline analysis

## 🛠️ Technical Stack

- **Python 3.x**
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Matplotlib**: Data visualization
- **Jupyter Notebook**: Interactive development environment

## 📁 Data Sources

The project utilizes multiple CSV datasets:
- `population.csv`: Global population data by country and year
- `fertility.csv`: Total fertility rates by country and year
- `life_expectancy.csv`: Life expectancy at birth by country and year
- `child_mortality.csv`: Child mortality rates by country and year
- `poverty.csv`: Extreme poverty rates by country and year
- `countries.csv`: Country metadata including regions and coordinates

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy matplotlib jupyter
```

### Running the Analysis
1. Clone the repository
2. Ensure all CSV data files are in the project directory
3. Open `World Progress Project.ipynb` in Jupyter Notebook
4. Run all cells to execute the complete analysis

## 📊 Sample Visualizations

The project generates several key visualizations:
- World population growth over time
- Country-specific fertility and mortality trends
- Regional scatter plots showing fertility vs. mortality correlations
- Poverty timeline analysis for specific countries
- Histogram comparisons of fertility rates across different time periods

## 🔍 Key Functions

### `stats_for_year(year, big_50)`
Returns population, fertility, and child mortality statistics for the top 50 most populous countries in a given year.

### `pop_for_year(year, big_50)`
Calculates total population for the top 50 most populous countries in a specific year.

### `poverty_timeline(country_name)`
Generates a timeline visualization of poverty trends for a specified country.

## 📈 Notable Findings

- **Bangladesh Growth**: Population growth rate decreased from 2.65% (1980) to 1.15% (2010)
- **Global Fertility**: Significant decline in fertility rates globally from 1962 to 2010
- **Poverty Reduction**: 14.25% of global population lived in extreme poverty in 2010
- **Regional Patterns**: Sub-Saharan Africa has the highest representation in top 50 populous countries

## 🤝 Contributing

This project is open for contributions. Feel free to:
- Add new analysis methods
- Include additional datasets
- Improve visualizations
- Enhance documentation

## 📄 License

This project is available for educational and research purposes.

---

*This analysis provides valuable insights into global development patterns and can serve as a foundation for understanding world progress indicators.*
