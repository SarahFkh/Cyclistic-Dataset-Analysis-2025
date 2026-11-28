# Cyclistic-Dataset-Analysis-2025
# Cyclistic (Divvy) Bike-Share Analysis (2025): Converting Casual Riders into Annual Members

## Project Overview
This case study analyzes **5.55 million raw bike-share records** (5.40 million cleaned trips) across Chicago in 2025 to uncover behavioral differences between **annual members** and **casual riders**. Using the Google Data Analytics framework (**Prepare, Process, Analyze, Share, Act**), this project provides data-backed marketing and operational recommendations to convert repeat casual riders into profitable annual members.

* **Tools Used:** Google BigQuery (SQL), Tableau Desktop, WPS Writer
* **SQL Script:** [View Full BigQuery Analysis](./cyclistic_2025_analysis.sql)
* **Interactive Dashboard:** *(Paste your Tableau Public link here)*

---

## 1. Prepare: Data Source & Integrity
* **Dataset:** 12 monthly Divvy trip files (January–December 2025), combined in Google BigQuery into `TripData_merged` (**5,552,994 raw rows**).
* **Credibility & Privacy:** First-party data collected directly from Divvy/Motivate International Inc. It is reliable, unbiased, and fully anonymized—meaning individual users cannot be tracked across multiple rides.
* **Architecture:** The raw table was kept untouched; all transformations and cleaning rules were written into a separate production table (`trips_clean`).

---

## 2. Process: Data Exploration & Cleaning
After standardizing text casing, trimming whitespace, and casting timestamps and coordinates (`SAFE_CAST`), an audit revealed key data quality patterns that shaped the cleaning pipeline:

### Key Data Audit & Cleaning Rules
1. **Handled Missing Station Names Without Bias:** **1,859,740 rides (33.5%)** were missing a start or end station name—almost exclusively on electric bikes (**50.6%** of casual e-bikes and **51.9%** of member e-bikes vs. **<1%** on classic bikes) because e-bikes can be locked outside official docks. Instead of deleting these rows (which would severely undercount e-bike adoption), nulls were labeled `'Unknown Station'` and excluded *only* from station-level queries.
2. **Removed Invalid Durations & Outliers:** Filtered out **157,332 anomalous records** to protect duration metrics from system faults and unreturned bikes:
   * **Under 60 seconds:** 147,401 rides (2.65%), including 29 zero-second trips (false starts and docking faults).
   * **Over 6 hours:** 9,931 rides (lost/stolen bikes, jammed dock latches, or e-bike battery/GPS drops).
   * **Sensitivity Check:** Capping rides at 6 hours stabilized the upper tail (bringing casual P95 from 60.0 min to 57.9 min) while keeping median durations intact (11.0 to 11.9 min for casuals; 8.0 to 8.7 min for members).
3. **Removed Maintenance Depots, Kept Temp Stations:** Removed **140 staff maintenance trips** at `Hastings St Depot LWS` and `Hubbard St Depot`, while retaining valid customer stations marked `(Temp)` (such as `Wood St & Taylor St`, with 10,726 rides).
4. **Enforced Exact 2025 Date Window:** Removed **51 rides** that started on December 31, 2024 (captured in January's file due to 2025 end timestamps).
5. **Feature Engineering:** Created `ride_length_sec`, `ride_length_min`, `day_of_week`, `weekday_name`, `month_num`, `month_name`, `start_hour`, `ride_date`, and `is_round_trip` (set to `NULL` when either station was `'Unknown Station'`).

**Final Cleaned Dataset (`trips_clean`):** **5,395,662 valid rides** (97.17% retention).

---

## 3. Analyze: Key Findings

### Overall Ridership & Trip Duration
| Rider Type | Total Rides | Share | Avg Duration | Median (P50) | 90th Percentile | 95th Percentile |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Casual** | 1,913,048 | 35.5% | 19.0 min | 11.9 min | 39.4 min | 57.9 min |
| **Member** | 3,482,614 | 64.5% | 12.0 min | 8.7 min | 23.4 min | 30.8 min |

* **Members drive total volume:** Annual members took nearly two out of every three rides (**64.5%**), outnumbering casual riders in every single month.
* **Casual rides are 37% longer at the median (and heavily right-skewed):** A typical casual ride lasts **11.9 minutes** vs. **8.7 minutes** for members, with **15.5% of casual rides** exceeding 30 minutes (including **89,359 rides over 1 hour**). Meanwhile, **75.9% of member trips** finish in 15 minutes or less.

### Seasonality & Weekly/Hourly Patterns
* **Extreme seasonal sensitivity among casual riders:** **47.5%** of all annual casual rides occurred in Summer vs. only **4.0%** in Winter (an **11.8x** seasonal surge, and **13.8x** from January to August). Member ridership was far steadier (**36.0%** in Summer vs. **9.9%** in Winter—only a **3.6x** seasonal shift), shifting casual riders' share of total system rides from **18.4% in Winter** to **42.1% in Summer**.
* **Mid-week vs. weekend peaks:** Members rode most Tuesday through Thursday (**10,620–10,865 rides/day**) and dipped on weekends (**7,199–8,455/day**). Casual riders showed the exact opposite pattern—averaging **4,010–4,210 rides/day** Monday through Wednesday before climbing to **7,595/day on Saturdays**, nearly matching member volume.
* **Commute spikes vs. afternoon leisure curves:** On weekdays, member rides spiked sharply at **8:00 AM and 5:00 PM**, while casual riders showed no morning rush spike and peaked smoothly between **12:00 PM and 4:00 PM** (with a secondary **5:00 PM** bump of 23,888 rides on Mondays). On weekends, members' commute spikes disappeared and both groups followed a midday leisure curve.
* **Time-of-day duration shift:** Casual trips stretched to **23–24 minutes** from late morning through midday (peaking at **24.2 min** on weekends at 11:00 AM) but dropped to **10.9 minutes at 6:00 AM**, revealing utility/commute trips early in the day. Member trips stayed flat all day at **10–13 minutes**.

### 3.4 Day-of-Week Ridership
* **Mid-week commuter peak vs. weekend leisure surge:** Across a full 52-week year, members rode most Tuesday through Thursday (**10,620–10,865 rides/day**) and dipped on weekends (**7,199–8,455/day**).
* **Saturday closes the volume gap:** Casual riders averaged only **4,010–4,210 rides/day** Monday through Wednesday before climbing to **7,595 rides/day on Saturdays**, nearly matching members' Saturday volume (**8,455/day**).

### 3.5 Hourly Demand Patterns
* **Weekday rush-hour spikes vs. smooth afternoon curves:** On weekdays, member rides spiked sharply at **8:00 AM** and **5:00 PM**, while casual riders showed no morning commute spike and built steadily toward a **12:00 PM–4:00 PM** afternoon peak (with a secondary **5:00 PM** bump of **23,888 rides** on Mondays).
* **Converging weekend curves:** On weekends, members' rush-hour spikes disappeared and both groups followed a single midday leisure curve peaking around **3:00 PM**.

### 3.6 Trip Duration by Hour of Day
* **Early-morning utility vs. midday sightseeing:** Casual trip lengths jumped to **23–24 minutes** from late morning through midday (peaking at **24.2 min** on weekends at 11:00 AM), but dropped to **10.9 minutes at 6:00 AM**, revealing quick morning utility/commute trips.
* **Flat all-day member duration:** Member trip lengths stayed tightly clustered at **10–13 minutes** across all hours of the day.

### 3.7 Bike Preference & Geographic Split
* **Classic bike duration separates the groups:** Both groups chose electric bikes roughly two-thirds of the time (**65.2%** casual, **63.4%** member). However, on classic bikes, casual riders averaged **26.0 minutes** (median **16.2 min**)—more than double members' **12.9 minutes**. Switching to an e-bike cut average casual duration by **42.7%** (to **14.9 min**).
* **Zero overlap in top 10 start stations:** Casual riders clustered along Chicago's Lakefront Trail and attractions—led by **DuSable Lake Shore Dr & Monroe St (30,668)**, **Navy Pier (26,914)**, and **Streeter Dr & Grand Ave (23,248)**—while members started near commuter rail and downtown corridors (**Kingsbury St & Kinzie St (30,876)**, plus **Clinton St** stations near Union Station and Ogilvie Transportation Center).
* **Two distinct route networks:** Of the top 10 busiest routes, **7 were short neighborhood hops in Hyde Park** around the University of Chicago (where members made up **71.9%–82.7%** of rides and casuals made up **17.3%–28.1%**), while **3 were lakefront sightseeing corridors** from Shedd Aquarium through Monroe St to Navy Pier/Streeter Dr (**91.0%–93.6% casual**).

### 3.7 Bike Type Preference & Usage
* **Electric bikes lead across both groups:** Both casual riders (**65.2%**) and members (**63.4%**) chose electric bikes roughly two-thirds of the time.
* **Classic-bike duration separates the groups:** On classic bikes, casual riders averaged **26.0 minutes** (median **16.2 min**)—more than double members' **12.9 minutes** (median **9.2 min**). Switching to an e-bike cut average casual duration by **42.7%** (to **14.9 min**).

### 3.8 Top 10 Start Stations
* **Zero overlap between top stations:** Casual riders started exclusively along Chicago's Lakefront Trail and tourist landmarks—led by **DuSable Lake Shore Dr & Monroe St (30,668)**, **Navy Pier (26,914)**, and **Streeter Dr & Grand Ave (23,248)**.
* **Transit-anchored member hubs:** Top member stations clustered near downtown offices and commuter rail hubs, led by **Kingsbury St & Kinzie St (30,876)** and **Clinton St / Canal St** stations beside Union Station and Ogilvie Transportation Center.

### 3.9 Top 10 Station-to-Station Routes
* **Hyde Park campus corridors vs. Lakefront sightseeing:** Seven of the top 10 busiest routes were bidirectional short hops in Hyde Park around the University of Chicago (led by **Ellis Ave & 60th St ↔ Ellis Ave & 55th St** with **8,669 combined rides**), where members made up **71.9%–82.7%** of trips and casual riders made up **17.3%–28.1%**.
* **One-way tourist corridors:** The remaining three top routes ran northbound along the waterfront from **Shedd Aquarium** through **Monroe St** to **Navy Pier / Streeter Dr**, where casual riders accounted for **91.0%–93.6%** of all trips.

---

## 4. Act: Business Recommendations

1. **Convert Neighborhood & Commute-Hour Casual Riders First:** Focus membership conversion offers on casual riders using the **Hyde Park / University of Chicago corridors** (where casual riders already behave like local members) and those riding **<15 minutes during weekday rush hours (6:00–9:00 AM and 4:00–7:00 PM)** via targeted in-app "Commuter Savings" prompts.
2. **Launch Spring Pre-Peak Acquisition Campaigns:** Concentrate marketing spend in **April and May** ahead of the **47.5% Summer surge**, offering a discounted **7-day or 30-day trial membership** at checkout for weekend afternoon riders so they experience free unlocks on their Monday morning commute.
3. **Introduce Classic-Bike "Long Ride" Upgrade Prompts:** Target casual riders taking **20+ minute classic-bike leisure rides** along the lakefront (**Monroe St**, **Navy Pier**, **Millennium Park**) with post-ride messaging showing how an annual membership eliminates per-minute overage fees.
4. **Align Fleet Rebalancing with Rider Shifts:** Prioritize lakefront restocking before **10:00 AM on weekends**, then shift bike redistribution toward downtown rail hubs (**Clinton St**, **Kingsbury St**) and neighborhood corridors before **7:00 AM and 4:00 PM on weekdays**.
