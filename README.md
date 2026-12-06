# Percentage Distribution

- **Author:** Juan de Dios Flores
- **Data Source:** INEGI (population aged 12 and older)
- **Processed Data:** [View Google Sheets](https://docs.google.com/spreadsheets/d/1fcoGaYhvG-ccCWWhd5IyV5NWQL2Th_P/edit?usp=drivesdk&ouid=100272772)
- **Interactive Dashboard:** [View Looker Studio Report](https://datastudio.google.com/reporting/ca841b64-6dcc-43b7-ac00-d352f789b718)

## Description

Reorganization of an original tabulated sheet (`Hoja 1`) into a normalized flat table (`Base_Looker`) to analyze relative participation (`Percentage distribution (%)`) and time spent (`Average hours per week`) among the population aged 12 and older across selected activities, making visualization and filtering in Looker Studio easier.

## Data Structure (`Base_Looker`)

- `Locality size` (3 categories): national, fewer than 2,500 inhabitants, 2,500 inhabitants and more
- `Sex`: Women, Men
- `Relationship to head of household`: Household heads, Other household members
- `Selected activity` (9 activities): care for household members, domestic work, market work, community work, and their combinations
- `Percentage distribution (%)`
- `Average hours per week`

## Project Captures

### 1. Original Sheet (`Hoja 1`)
![Original sheet with methodological notes and precision indicators](datos-desordenados-PM.jpeg)

### 2. Clean Data for Visualization (`Base_Looker`)
![Normalized table in Google Sheets ready for Looker Studio](datos-ordenados-PM.jpeg)

### 3. Looker Studio Dashboard
![Dashboard of percentage distribution and average hours](dashboard-en graficas-PM.jpeg)
