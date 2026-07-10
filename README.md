# Analysis of Cambodia's Digital Transformation (2010–2025)

This project analyzes Cambodia's digital transformation journey from 2010 to 2025 using data from the World Bank and the United Nations. It examines key indicators related to internet access, mobile connectivity, economic growth, urbanization, e-government, and cybersecurity to understand Cambodia's progress in the digital era.

## Project Structure

```
Final_Project/
├── data/
│   └── Cambodia_Digital_Transformation_2010_2025.csv
├── notebooks/
│   └── Cambodia_Digital_Transformation_2010_2025.ipynb
└── README.md
```

## Dataset

The dataset contains **10 indicators** for Cambodia spanning **16 years** (2010–2025):

| Indicator | Description |
|-----------|-------------|
| Population total | Total population of Cambodia |
| Internet users (% of population) | Percentage of population using the internet |
| Fixed broadband subscriptions (per 100 people) | Fixed broadband connections per 100 people |
| GDP per capita (current US$) | Gross domestic product per capita in US dollars |
| Urban population (% of total) | Percentage of population living in urban areas |
| Secure Internet servers (per 1 million people) | Number of secure internet servers per million people |
| Access to electricity (% of population) | Percentage of population with access to electricity |
| ICT service exports (% of service exports) | ICT services as a percentage of total service exports |
| E-Government Development Index (EGDI) | United Nations index measuring e-government development |
| Mobile cellular subscriptions (per 100 people) | Mobile subscriptions per 100 people |

**Note:** Some values are missing (N/A) for 2024–2025 due to data not yet being released. The EGDI is published every 2 years, so odd years are N/A.

## Data Sources

- **World Bank**: [World Development Indicators](https://databank.worldbank.org/source/world-development-indicators)
- **United Nations**: [E-Government Knowledge Base](https://publicadministration.un.org/egovkb/)

## Notebook Sections

1. **Introduction** – Project purpose and data overview
2. **Data Preparation** – Data loading, cleaning, and missing value analysis
3. **Exploratory Data Analysis (EDA)** – Trend analysis for each indicator
4. **Correlation Analysis** – Relationships between indicators
5. **Feature Engineering** – Era-based analysis and category grouping
6. **Key Insights** – Summary of findings
7. **Prediction** – Forecasting future trends
8. **Conclusion** – Final observations and recommendations

## Indicator Categories

Indicators are grouped into four major categories for analysis:

- **Digital Connectivity**: Internet users, mobile subscriptions, fixed broadband
- **Economic Development**: GDP per capita, ICT service exports
- **Social Development**: Population, urban population, electricity access
- **Digital Government & Security**: Secure internet servers, EGDI

## Era-Based Analysis

The project analyzes trends across four distinct periods:

| Era | Period | Description |
|-----|--------|-------------|
| Early | 2010–2014 | Initial digital adoption phase |
| Growth | 2015–2019 | Rapid digital expansion |
| COVID | 2020–2021 | Pandemic-driven digital acceleration |
| Recovery | 2022–2025 | Post-pandemic digital recovery |

## Key Findings

- **Internet users** grew from 1.26% (2010) to approximately 68.5% (2024), a **5,334% increase**
- **Secure internet servers** saw the highest growth at **118,413%**, indicating strong cybersecurity infrastructure development
- **Fixed broadband subscriptions** increased by **1,586%** over the period
- **GDP per capita** more than doubled, growing from $952 (2010) to $2,872 (2025)
- **Access to electricity** expanded from 31.1% to 95.0%, supporting digital infrastructure

## Requirements

- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- Jupyter Notebook

## How to Run

1. Clone this repository
2. Install required packages:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Open and run the notebook:
   ```bash
   jupyter notebook notebooks/Cambodia_Digital_Transformation_2010_2025.ipynb
   ```
