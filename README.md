# mcda

# Multi-Criteria Decision Analysis for Sustainable Cities — Honours Dissertation (2024)

**Course:** Honours Dissertation — Business Analytics & Technology  
**Topic:** Multi-Criteria Decision Analysis (MCDA) comparing cities on accessibility, sustainability, and livability.  
**Cities:** New York, Shanghai, Marrakech, Milton Keynes  

## TL;DR
- **Goal:** Rank cities based on multiple indicators using MCDA.  
- **Methods:** Weighted Sum Model (WSM), Analytic Hierarchy Process (AHP), TOPSIS, and Sensitivity Analysis.  
- **Data:** Open-source datasets on transportation, environment, infrastructure, and quality of life.  
- **Output:** City rankings + recommendations for policymakers.  

## Findings
- **New York** scored highest on infrastructure but weaker on sustainability.  
- **Shanghai** ranked high on accessibility, mid on livability.  
- **Marrakech** strong on sustainability metrics, weaker on infrastructure.  
- **Milton Keynes** moderate scores across most criteria.  

TOPSIS & AHP results aligned on top-ranked cities, while sensitivity analysis showed results stable under small weight changes.

## Project Structure
```
.
├── README.md
├── data/             # input datasets for MCDA
├── code/             # Python/R scripts for AHP, TOPSIS, WSM
├── results/          # ranking tables, plots, sensitivity analysis
└── report/           # final dissertation PDF
```

## Next Steps
- Add GIS visualizations for city indicators.  
- Deploy as interactive dashboard (Streamlit/Power BI).


