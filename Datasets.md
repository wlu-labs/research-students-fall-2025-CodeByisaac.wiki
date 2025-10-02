### GridStatus API - live grid data (real-time electricity supply, demand and pricing data).<br>
   link1 (overview)- https://opensource.gridstatus.io/en/latest/ <br>
   link2 (Live dashboard + Price California) - https://www.gridstatus.io/live/caiso

relevant features for my project:<br>
Electricity pricing - realtime_lmp, dayahead_lmp (for when to v2g)<br>
Grid demand - current_load, forecast (for when grid needs power support)

wrote script to get real electricity pricing and grid demand data for temporal optimization:<br>
gridstatus_setup.py
- Connects to multiple grid ISOs (CAISO, PJM, ERCOT, NYISO)
- Downloads 7 days of real time pricing data
- Downloads day-ahead pricing forecasts
- Collects grid demand/load data
- Automatically identify optimal V2G hours (when prices are high + demand is high)
- Calculates potential revenue from V2G operations

Created EDA Notebook for data understanding for V2G project

  


### EV Dataset Paper - Large scale user behavior
Title: A dataset for multi-faceted analysis of electric vehicle charging transactions
| Aspect | Details |
|---|---|
| Problem Addressed | Existing EV charging datasets are too small, limited scope, or experimental, making it difficult to model real world EV charging behavior, schedule charging/discharging, or design personalized/grid aware solutions. | 
| Key Methodologies | Real time data collection via machine-to-machine communication using OCPP protocol; Data Includes 72,856 sessions from 2,337 EV users and 2,119 chargers over one year; Clustering methods(k-means) used to classify user behavior | 
| Main Findings & Contributions | Identified 4 main EV user charging patterns (brief evening, overnight, irregular); Most EV users charge every 3.43 days; ~91% charge weekly or more; Common behavior: evening arrival, morning departure (key for V2G scheduling); Idle time post-charging = opportunity for grid services     |
| Limitations & Open Questions | Data is from a single commercial operator; No real-time electricity pricing or grid load data included; No feedback on user preferences or charging satisfaction |
| Relevance to Project | WHEN: Arrival/departure trends help identify optimal V2G scheduling; ROI: Frequent charging & idle time insights help maximize financial return from V2G |

Citaition<br>
Baek, K., Lee, E. & Kim, J. A dataset for multi-faceted analysis of electric vehicle charging transactions. Sci Data 11, 262 (2024). https://doi.org/10.1038/s41597-024-02942-9