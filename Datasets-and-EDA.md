### GridStatus API - live grid data (real-time electricity supply, demand and pricing data).<br>
   link1 (overview)- https://opensource.gridstatus.io/en/latest/ <br>
   link2 (Live dashboard + Price California) - https://www.gridstatus.io/live/caiso

relevant features for my project:<br>
Electricity pricing - realtime_lmp, dayahead_lmp (for when to v2g)<br>
Grid demand - current_load, forecast (for when grid needs power support)

#### **Created EDA Notebook for data understanding for V2G project**<br>
System operator: CAISO (California independent system operator) <br>
Collecting data from **2025-09-26 to 2025-10-03** <br>

##### **Real-time pricing data** (WHEN V2G is profitable) <br>
Collected 5,943 pricing records <br>
Price statistics:
-   Average: $33.56/MWh
-   Min: $-26.17/MWh   when we want to charge EV (surplus of electricity that exceeds demand)
-   Max: $154.47/MWh  when price is high we do v2g to sell at a profit
-   Std dev: $18.45/MWh shows variability
<img width="1121" height="728" alt="image" src="https://github.com/user-attachments/assets/30980da5-6364-479d-835a-78546936274f" />
WHEN to discharge(V2G): <br>
  Peak pricing hours: [0,6,17,18,21,22,23] <br>
  Average peak price: $45.43/MWh <br>

##### **Grid load/demand data**(WHEN the grid needs power support (high demand))<br>
hours when V2G can provide support by supplying energy from EV to grid <br>
Collected 2,021 load records <br>
Load statistics: 
-   Average: 25166.46 MW
-   Peak: 31383.00 MW well above average → support needed.
-   Min 19594.00 MW
<img width="1096" height="649" alt="image" src="https://github.com/user-attachments/assets/d360e28c-b63a-41df-a3a5-9369eca08b2a" />
<br> WHY grid needs V2G: <br>
-   High demand hours: [16, 17, 18, 19, 20, 21] <br>
-   Peak demand: 31383.00 MW <br>
-   Average demand: 25166.46 MW <br>

##### V2G Revenue Opportunities-(when to discharge EVs back to the grid (V2G) for maximum revenue, by combining Real-time electricity price (LMP) and Grid demand (MW))
<img width="1101" height="731" alt="image" src="https://github.com/user-attachments/assets/cdd13d89-4b70-41c4-b9d5-34504b476b7a" /> <br>
- Optimal V2G Hours 17, 18, 19, 20, 21, 22 (5pm-10pm) <br>
- Daily Revenue Potential $4.61 per vehicle  <br>
- Best Single Hour Revenue $0.47 (likely around 6–7 PM) <br>
These hours align with peak grid stress and highest prices, which is ideal for V2G discharging. <br>
Optimal V2G Schedule tells us what to do each hour. Charge when prices are low, hold during neutral hours, and discharge when the grid needs it most and prices are high.  this Makes it easy to automate battery management.

##### Insights for Implementation:
1. **WHEN (Temporal)**: Clear peak pricing hours identified
2. **WHY (Grid Intelligence)**: High demand correlates with high prices
3. **ROI (Financial)**: Positive revenue potential demonstrated
4. **WHO (Personalization)**: EV User behaviour Patterns(from Nature paper)  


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