### Key findings analysis

#### WHEN Component:
<img width="1121" height="728" alt="image" src="https://github.com/user-attachments/assets/30980da5-6364-479d-835a-78546936274f" />

Optimal V2G Discharge Window: 5pm-10pm(Hours 17-22)
- clear 6-hour window for maximum profit
- $4.61 daily revenue per vehicle
- peak hour revenue: $0.47/hour
insight: negative prices at night(-$26.17/MWh)<br>
This means grid will PAY YOU to consume electricity during surplus;<br> 
Huge opportunity for buy-low, sell-high strategy

#### WHY Component:
<img width="1096" height="649" alt="image" src="https://github.com/user-attachments/assets/d360e28c-b63a-41df-a3a5-9369eca08b2a" />
Grid Stress Hours: 4pm-9pm (Hours 16-21)
- Peak demand: 31,383 MW (24% above average)
- Perfect alignment with pricing peaks
- Grid genuinely needs V2G support during these hours

#### V2G Revenue Opportunities - ROI component:
<img width="1101" height="731" alt="image" src="https://github.com/user-attachments/assets/cdd13d89-4b70-41c4-b9d5-34504b476b7a" />

Buy-Low, Sell-High Opportunity:
Charge at: -$26.17/MWh (grid pays you)<br>
Discharge at: $154.47/MWh (you get paid)<br>
Spread: $180.64/MWh = $0.18/kWh profit potential<br>

For 10 kWh daily cycle:<br>
Max theoretical profit: $1.81/day<br>
Realistic profit (accounting for losses): $1.20-1.50/day<br>
Monthly revenue: $36-45 per vehicle<br>


#### WHO component (User Behavior Analysis):
Nature EV Dataset Analysis
Dataset: 72,856 sessions from 2,238 users and 2,119 chargers
Source: Nature Scientific Data 2024
<img width="1101" height="731" alt="image" src="https://github.com/user-attachments/assets/c330cbf8-197e-4f69-b805-3230d6216060" />


- 4 user types identified: Brief evening, overnight, irregular, frequent
- Average charging frequency: Every 3.43 days
- 91% charge weekly or more
- Key pattern: Evening arrival -> Morning departure(Perfect for V2G)
- Idle time insight: Cars stay connected post-charging= V2G opportunity

finding analysis:
1. Peak Arrival Hours Identified: 15-20(3PM - 8PM)
* Most common : 18:00 (6,512 sessions = 8.9% of all sessions)
* These are prime V2G discharge windows
2. User Clusters Identified
* Afternoon chargers: 61.7% (largest group)
* Evening chargers: 21.7% (prime V2G candidates)
* Morning chargers: 15.7%
* Night chargers: 0.9%


#### V2G Scheduler:
<img width="573" height="355" alt="image" src="https://github.com/user-attachments/assets/810c349a-676a-49c1-af3e-725f4b410cac" />

This is the actionable output:
- Green = CHARGE(low price, low demand)
- Orange = HOLD(neutral conditions)
- RED = V2G DISCHARGE(high price, high demand)
- Simple, automatable, profitable <br>
This is becomes the input to my temporal optimizer


