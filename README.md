# Machine Learning for Influenza and Infectious Disease
Code for the thesis of Jennifer Park (TUM, supervised by Prof. Ziyue Li): probabilistic national US ILI forecasting (h = 1 to 4 weeks, WIS, publication lags 0/1/2) with LLM-extracted CDC policy features, OxCGRT indicators and weather.

## Run order 
1. 01_Wayback_cdc_policy_scraper
2. 02_Data_collection
3. 03_CDC_Policy_handler
4. 04_Weather_prep
5. 05_Main_run

In step 5, set `LAG = 0`, `1` and `2` and run the notebook once for each. 
The Main run is responsible for the majority of results, a version of the merged dataset was provided, as own extractions (steps 1-4) may differ.

## Inputs not included
- `ILINet.csv` from CDC FluView (downloaded manually)
- `OxCGRT_nat_latest.csv` from the Oxford COVID-19 Government Response Tracker
- The Wayback panel (step 1) and the rating cache of step 3, so the extraction can be reproduced without repeating the API calls
- Human ratings
 
## Requirements
Python 3.13 and the packages in Appendix A.5 of the thesis

## Notes
- Results depend on the saved LLM ratings. Rerunning the extraction can give different ratings.
- The 30 explanation ratings and the 60 human validation labels were made by hand.
- Paths for the required files at the top of each notebook (`BASE`), Google Drive etc. have to be adjusted.
- Secrets like OpenAI API Key need to be filled in.
- Model weights are not provided, so results may differ slightly.
