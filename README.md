# Cyclistic-Dataset-Analysis-2025
# Cyclistic (Divvy) Bike-Share Case Study (2025): Converting Casual Riders into Annual Members

## Introduction
This case study was completed as part of my **Google Data Analytics Professional Certificate Capstone**. Cyclistic is a fictional bike-share company in Chicago built on real, publicly available, privacy-secured Divvy trip data.

As a junior data analyst on the marketing analytics team at Cyclistic, my goal is to help the Director of Marketing maximize annual memberships—the primary driver of Cyclistic's long-term growth. Using **2025 Divvy Trip Data** alongside official service, membership pricing, and docking rules, I followed the six-step data analysis process (**Ask, Prepare, Process, Analyze, Share, Act**) to uncover behavioral insights and deliver data-backed recommendations.

* **Tools Used:** Google BigQuery (SQL), Tableau Desktop, WPS Writer
* **Full SQL Script:** [View on GitHub](https://github.com/SarahFkh/Cyclistic-Dataset-Analysis-2025/blob/main/Cyclistic_Analysis.sql_2025)
* **Analysis Result file:** [View on Kaggle](https://www.kaggle.com/datasets/sarahsallam5/divvy-2025-bike-share-analysis)
* **Data Used** [Divvy Dataset](https://divvy-tripdata.s3.amazonaws.com/index.html)

---

## 1. Ask
The primary business objective is to design a data-driven marketing strategy that converts casual riders (single-ride and full-day pass users) into annual members. This analysis answers two core questions:
1. **How do annual members and casual riders use Cyclistic bikes differently?**
2. **Why would casual riders buy Cyclistic annual memberships?**

---

## 2. Prepare
* **Data Collection & Scale:** Downloaded all 12 monthly Divvy trip files for **January through December 2025** and merged them in Google BigQuery into one raw table (`TripData_merged`) containing **5,552,994 rides**—a volume that made BigQuery ideal for fast, scalable SQL processing.
* **Data Integrity & Privacy:** The dataset is first-party data from a primary source, making it reliable, credible, and free of sampling bias. Because all personally identifiable information (PII) is stripped for privacy, individual riders cannot be tracked across multiple trips.
* **Non-Destructive Workflow:** The raw `TripData_merged` table was kept completely untouched; all standardization and cleaning steps were written into a new production table (`trips_clean`).

* ### Credibility and privacy
 
- The data is first-party data from the bike-share operator, so it is original and reliable: timestamps and GPS are recorded by the system, not typed in by hand.
- It is published for public use and contains no personal information, so riders cannot be identified. That also means I cannot tell whether rides were taken by different people or by the same person many times.
- Limitations: no price paid, no rider age or home area, and missing station data on many electric bike rides (see below).
- 
### Standardizing the data
 
- Trimmed whitespace, lowercased `rideable_type` and `member_casual`, and converted timestamps to TIMESTAMP and coordinates to FLOAT64 with `SAFE_CAST`.
- **Why:** inconsistent text splits one category into several, and wrong data types break date and distance calculations.
- Checked for duplicates: there were none. Missing station names and IDs were replaced with `Unknown Station` and `Unknown ID` using `COALESCE`.


### Data Exploration findings:
Initial profiling of `TripData_merged` revealed seven key findings:
1. **Unique IDs:** Confirmed zero duplicate `ride_id` values; all IDs were exactly 16 characters long.
2. **Bike Types:** `rideable_type` contained only two valid categories: `classic_bike` and `electric_bike`.
3. **Missing Station Names on E-Bikes:** Null values in station name and ID columns occurred almost entirely on electric bikes—consistent with Divvy's policy allowing e-bikes to be locked outside official docking stations.
4. **Station IDs:** Contained inconsistent/null formatting and offered no analytical value beyond station names, so station names were prioritized for geographic analysis.
5. **Rider Types:** `member_casual` contained only two clean values: `member` and `casual`.
6. **Coordinates:** Latitude and longitude columns contained zero null values.
7. **Internal Operations:** Identified non-customer maintenance trips tied to docking stations containing `DEPOT`.

### Missing station names by bike and rider type (raw data)
 
| Bike | Rider | Rides | Missing a station | % missing |
|---|---|---|---|---|
| Classic | Casual | 672,675 | 4,724 | 0.7% |
| Classic | Member | 1,275,366 | 909 | 0.1% |
| Electric | Casual | 1,326,822 | 671,508 | 50.6% |
| Electric | Member | 2,278,131 | 1,182,599 | 51.9% |
| **Total** | | **5,552,994** | **1,859,740** | **33.5%** |
 
About half of electric bike rides (51.4%) have no station, versus 0.3% of classic bike rides. The gap is concentrated on electric bikes, not spread randomly across the data.

---

## 3. Process
To ensure accurate duration and geographic calculations without distorting rider behavior, the following cleaning rules were applied:

1. **Standardized Types & Handled Missing Station Names Without Bias:**
   * Trimmed whitespace, lowercased `rideable_type` and `member_casual`, and cast timestamps (`TIMESTAMP`) and coordinates (`FLOAT64`) using `SAFE_CAST`.

 **Invalid durations.** I kept rides lasting between 60 seconds and 6 hours.
- Under 60 seconds (including 29 rides of exactly 0 seconds) are likely false starts or docking faults.
- Rides over 12 hours (including 5,585 over 24 hours) are likely lost, stolen or improperly docked bikes.
- Rides of 6 to 12 hours are likely caused by battery depletion, GPS loss or an incomplete wheel lock on electric bikes (401 rides), and jammed dock latches or riders leaving before the dock locked on classic bikes (1,574 rides). These causes are likely explanations, not confirmed ones.
- In total, 9,799 rides over 6 hours (0.18% of the data) were removed.
-
**Missing station names.**  1,859,740 rides (33.5%) were missing at least one station name. I kept them, labeled the stations `Unknown Station`, and exclude them only from station-level analysis. Deleting them would have under-counted electric bike use and distorted the member vs. casual comparison.

| Bike Type | Rider Type | Total Rides | Missing a Station | Missing % |
   | :--- | :--- | :---: | :---: | :---: |
   | **Classic** | Casual | 672,675 | 4,724 | 0.7% |
   | **Classic** | Member | 1,275,366 | 909 | 0.1% |
   | **Electric** | Casual | 1,326,822 | 671,508 | 50.6% |
   | **Electric** | Member | 2,278,131 | 1,182,599 | 51.9% |

**Maintenance locations (removed) and temporary stations (kept).** A keyword audit found two operations depots (Hastings St Depot LWS and Hubbard St Depot), which are staff moves. Stations labeled (Temp) were real customer docks (for example 10,726 rides at Wood St & Taylor St), so they were kept. Auditing the matches before filtering avoided deleting legitimate stations.
 
**Date window.** 51 rides started on December 31, 2024, because the monthly files are grouped by end time. They are excluded so the data covers exactly January 1 to December 31, 2025.
 
**Derived columns.** `ride_length_sec` and `ride_length_min`, `day_of_week` and `weekday_name`, `month_num` and `month_name`, `start_hour`, `ride_date`, and `is_round_trip`. The round-trip flag is `NULL` when either station is unknown, because round-trip status cannot be determined. Same-station rides were kept and flagged, not removed, since loop rides are genuine behavior.
 
### Cleaning log
 
| # | Step | Rule or reason | Rows affected | Rows remaining |
|---|---|---|---|---|
| 1 | Load raw data | 12 monthly CSVs unioned | n/a | 5,552,994 |
| 2 | Trim whitespace, fix types | Consistent text; timestamps and coordinates cast so ride length computes correctly | none | 5,552,994 |
| 3 | Duplicate `ride_id` rows | Duplicates inflate counts; none found | 0 | 5,552,994 |
| 4 | Replace missing stations with `Unknown Station` | E-bikes often lack stations; rides are kept so e-bike use is not lost | 0 removed (1,859,740 relabeled) | 5,552,994 |
| 5 | Remove rides under 60 seconds | False starts and docking faults (includes 29 rides of exactly 0 seconds) | 147,401 | 5,405,593 |
| 6 | Remove rides over 12 hours | Unreturned bikes or bikes not docked correctly (includes 5,585 rides over 24 hours, likely lost or stolen) | 7,824 | 5,397,769 |
| 7 | Remove electric bike rides of 6 to 12 hours | Likely battery depletion, GPS loss or incomplete wheel lock | 401 | 5,397,368 |
| 8 | Remove classic bike rides of 6 to 12 hours | Likely jammed dock latches or riders leaving before the dock locked | 1,574 | 5,395,794 |
| 9 | Remove test and maintenance rides (depots) | Staff moves, not customer rides | 132 (net) | **5,395,662** |

 
Notes on the log:
- The 29 zero-second rides are part of the 147,401, and the 5,585 rides over 24 hours are part of the 7,824, so neither is subtracted twice.
- The depot audit found 140 depot station appearances (start or end). The net 132 is what remained after the earlier rules, since a few depot rides were already removed as too short or too long.
- In total, the cleaning removed 157,383 rides (2.8% of the raw data)
- Final Cleaned Dataset (`trips_clean`)

---

## 4. Analyze & Share: Key Visual Findings

### 4.1 Overall Ridership & Trip Duration Distribution (2025)
| Rider Type | Total Rides | Share | Avg Duration | Median (P50) | 90th Percentile | 95th Percentile |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Casual** | 1,913,048 | 35.5% | 19.0 min | 11.9 min | 39.4 min | 57.9 min |
| **Member** | 3,482,614 | 64.5% | 12.0 min | 8.7 min | 23.4 min | 30.8 min |

* **Members dominate short commutes, while casuals own the long-ride tail:** Annual members concentrate heavily in quick, under-15-minute trips (**75.9%** of all member rides), whereas **15.5% of casual rides** exceed 30 minutes.
* **Volume flips past 30 minutes:** Once trips pass 30 minutes, casual riders flip from the minority into the majority of total volume—accounting for **55.3% of all 30–60 minute trips** (206,269 vs. 166,730 member rides) and **81.2% of all over-1-hour trips** (89,359 vs. 20,638 member rides).

### 4.2 Monthly Ride Volume and Duration (Jan–Dec 2025)
<img width="1347" height="811" alt="Monthly Rides volume" src="https://github.com/user-attachments/assets/1500a207-e183-427d-b9f6-5bd72e0696e8" />

* **Members drive core volume:** Annual members accounted for **64.5%** of all 2025 rides (3.48M vs. 1.91M casual rides), providing a steady baseline even in colder months when ridership dips to ~109K–122K per month.
* **Casual volume surges nearly 14x in warm weather:** Casual rides climbed from a January low of **23.4K** to an August peak of **323.1K**, capturing **42%** of total summer ridership between June and August before dropping sharply in November and December.
* **Consistent duration gap across all 12 months:** Casual riders spent significantly more time per ride than members every single month—peaking in August at **20.7 minutes** on average (**13.4 min** median) compared to **12.9 minutes** (**9.7 min** median) for members. Average ride duration exceeded median duration by 3 to 7 minutes across both groups, confirming that occasional long recreational rides pull the mean upward.

### 4.3 Seasonal Concentration: Nearly Half of All Casual Rides Happen in Summer
<img width="1347" height="811" alt="Seasonal Concetration" src="https://github.com/user-attachments/assets/17f4b3d4-3fc7-4067-a93a-cc5fac47dca1" />

* **Summer dominates casual demand:** **47.5%** of all annual casual rides (**909.3K rides**) occurred in Summer alone, compared to **36.0%** (**1.25M rides**) for annual members. Combined, Summer and Fall accounted for **76.9%** of casual ridership.
* **Winter drop-off hits casual riders hardest:** Only **4.0%** (**77.4K**) of casual rides took place in Winter, whereas annual members maintained **9.9%** (**343.5K**) of their yearly volume—over **4.4x** more winter rides than casual users.
* **Trip duration scales with warm weather:** Casual trip length peaked in Summer at **20.5 minutes** average (**13.2 min** median) and dropped to **11.4 minutes** (**7.4 min** median) in Winter, while member durations remained compact year-round (**10.0–12.8 min** average).

### 4.4 Average Daily Rides by Day of Week: Weekday Commuters vs. Weekend Explorers
<img width="1260" height="811" alt="Avg Daily Rides" src="https://github.com/user-attachments/assets/79470783-2fb1-4d5c-ba26-2d6f1bd61a7e" />

* **Members peak mid-week for commuting:** Annual members averaged **10,620 to 10,865 rides per day** between Tuesday and Thursday, compared to **7,199 to 8,455 rides per day** on weekends—a ~35% weekday surge driven by routine work and school commutes.
* **Casual ridership nearly doubles on weekends:** Casual riders averaged just **4,010 to 4,210 rides per day** from Monday through Wednesday, but jumped **89%** to **7,595 rides per day on Saturdays** (and **6,085 on Sundays**), closing most of the volume gap with members on weekends.

### 4.5 Hourly Riding Rhythms: Bimodal Commute Spikes vs. Afternoon Leisure Peaks
<img width="1347" height="790" alt="Hourly Rides" src="https://github.com/user-attachments/assets/fbc8831e-051d-4e54-a617-7d1b1adc0043" />

* **Members follow a classic commuter schedule:** On Monday through Friday, member rides spiked sharply during morning rush hour (**8:00 AM**, peaking at **51.3K rides on Tuesdays**) and evening rush hour (**5:00 PM**, peaking at **69.5K rides on Tuesdays** and **67.6K on Thursdays**), with a quiet midday trough.
* **Casual riders build steadily toward afternoon peaks:** Casual riders showed no morning commute spike—volume climbed gradually from late morning into a single broad afternoon peak between **2:00 PM and 5:00 PM**, hitting its highest hourly volume on Saturday afternoons (**31.4K–34.3K rides/hour** between 12:00 PM and 4:00 PM).
* **Members shift to casual patterns on weekends:** On Saturdays and Sundays, members' 8:00 AM and 5:00 PM commute spikes disappeared completely, mirroring casual riders with a single midday curve peaking around **1:00 PM–3:00 PM** (**~30K–33.6K rides/hour**).

### 4.6 Trip Duration by Hour of Day (Weekday vs. Weekend)
<img width="1347" height="811" alt="Trip Duration by hour" src="https://github.com/user-attachments/assets/923ec5eb-5ced-4ba5-a7f2-4b395964f894" />

* **Casual trip length peaks late morning to midday (10:00 AM–2:00 PM):** Casual ride duration climbed sharply after 7:00 AM to a peak of **23.3 minutes at 11:00 AM** (**23.1 min** at 10:00 AM)—nearly double casual riders' early-morning weekday commute duration (**10.9 min at 6:00 AM**).
* **Weekend casual trips stretch longest:** On weekends, casual trips averaged **24.2 minutes at 11:00 AM** (and **24.4 minutes** at noon on Sundays), confirming extended recreational and sightseeing usage.
* **Member duration stays consistently short all day:** Annual members maintained a remarkably flat duration profile across all 24 hours—ranging from **10.2 minutes** during the 6:00 AM morning commute to **12.8 minutes** during the 5:00 PM evening commute (**13.9 min** max on weekend afternoons), reflecting point-to-point transit utility.

### 4.7 Bike Preference by Rider Type: Both Groups Favor E-Bikes, but Casual Classic Trips Last Twice as Long
<img width="1346" height="811" alt="Bike Prefrence" src="https://github.com/user-attachments/assets/c610d1d1-9c5d-4ad2-a949-bbe3be77d4cf" />

* **Electric bikes lead equally across both groups:** Both casual riders (**65.2%, 1.25M rides**) and annual members (**63.4%, 2.21M rides**) strongly preferred electric bikes over classic bikes (~2-to-1 ratio), showing that e-bike demand is universal rather than segment-specific.
* **Casual classic-bike trips are significantly longer:** While electric bike rides stayed brisk for both groups (**14.9 min** avg / **10.2 min** median for casuals vs. **11.3 min** avg / **8.5 min** median for members), casual rides on classic bikes averaged **26.0 minutes** (**16.2 min** median)—more than double members' classic-bike duration (**12.9 min** avg / **9.2 min** median).
* **Pricing & leisure dynamics drive bike choice:** Because e-bikes carry per-minute usage fees even for members, riders use e-bikes for faster, direct trips—whereas casual leisure riders disproportionately choose classic bikes for unhurried recreational rides.

### 4.8 Top 10 Start Stations per Rider Type
<img width="1347" height="790" alt="Top 10 Station" src="https://github.com/user-attachments/assets/44967791-7634-4636-8ce6-6bcd4af3d700" />

| Metric (Top 10 Stations) | Casual Riders | Annual Members |
| :--- | :---: | :---: |
| **Combined Top-10 Rides** | 198,723 | 211,587 |
| **Mean Rides per Station** | 19,872 | 21,159 |
| **Median Rides per Station** | 18,838 | 19,703 |
| **Range (Min – Max)** | 10,971 – 30,668 | 17,622 – 30,876 |
| **Top-3 Station Share (of Top 10)** | 40.7% (80,830 rides) | 36.9% (77,987 rides) |

* **Zero station overlap:** Not a single station appears in both top-10 lists—every top casual station sits along the lakefront, parks, and tourist landmarks, while every top member station sits inland along commuter rail terminals and commercial/residential corridors.
* **Lakefront casual hubs:** All 10 top casual stations hug Lake Michigan and adjacent parks—led by **DuSable Lake Shore Dr & Monroe St (30,668)**, **Navy Pier (26,914)**, **Streeter Dr & Grand Ave (23,248)**, **Michigan Ave & Oak St (22,011)**, **Millennium Park (18,681)**, and **Shedd Aquarium (16,487)**.
* **Rail-anchored & residential member hubs:** Member volume is anchored by major commuter rail gateways—**Clinton St & Washington Blvd (25,288)**, **Canal St & Madison St (21,823)**, **Clinton St & Madison St (21,797)**, and **Clinton St & Jackson Blvd (18,028)** directly serve Ogilvie Transportation Center and Chicago Union Station, while **Kingsbury St & Kinzie St (30,876)** and the **Wells St / Clark St** corridor connect dense River North / Old Town residential blocks to downtown offices.
* **Demand spread:** Member top-10 stations stay tightly grouped between 17,622 and 30,876 rides (std dev 4,165), showing consistent weekday commuter demand across multiple downtown stops, whereas casual rides drop more steeply from 30,668 at Monroe St down to 10,971 at Michigan Ave & 8th St (std dev 5,920).

### 4.9 Top 10 two-Way Routes by Rider Type
<img width="1346" height="790" alt="Top 10 Routes" src="https://github.com/user-attachments/assets/ef2f236e-a658-49ab-a27e-0641317af7eb" />

* **Hyde Park campus corridors dominate overall route volume:** Seven of the top 10 most-traveled one-way routes are short hops around the University of Chicago in Hyde Park, heavily driven by annual members (**71.9% to 82.7%** of trips) commuting daily between dorms, transit, and campus buildings.
* **Lakefront routes are overwhelmingly casual and one-way:** The remaining three top routes run northbound along the waterfront (**Shedd Aquarium → DuSable Lake Shore Dr & Monroe St → Navy Pier / Streeter Dr & Grand Ave**) and are **91.0% to 93.6% casual**, suggesting leisure riders ride one way along the lakefront and stroll back or take other transit.

### 4.10 Trip Duration Distribution by Rider Type (2025)
<img width="1347" height="811" alt="Duration by rider" src="https://github.com/user-attachments/assets/adbf16af-3ff6-4b81-968e-85df24f1eaa2" />

* **Annual members**concentrate heavily in quick, under-15-minute commutes, whereas casual riders skew noticeably toward longer recreational trips—outnumbering members in absolute ride volume on every trip lasting over 30 minutes.
Once trips pass 30 minutes, casual riders flip from the minority into the majority of total volume. Casual riders account for 55.3% of all 30–60 min trips (206,269 vs. 166,730 member rides) and 81.2% of all over 1 hr trips (89,359 vs. 20,638 member rides).
**Long-Ride Tail (30+ Minutes):** 15.5% of all casual rides (295,628 trips) last over 30 minutes—nearly 3× the member rate of 5.4% (187,368 trips). On over 1 hr rides specifically, casual riders are 7.8× as likely to take an hour-plus trip (4.7% vs. 0.6%) and generate 4.3× more raw hour-plus rides despite representing only 35.5% of overall system volume.
 **Divvy's standard single-ride and day-pass pricing structures** (plus annual member 45-minute included classic bike limits) align directly with this split: members optimize for frequent, short point-to-point utility trips, while casual riders treat bikes as leisure/sightseeing rentals—making casual riders who take repeated 30–60 minute trips prime candidates for targeted annual membership or multi-ride pass promotions.
---

## 5. Act: Business Recommendations

1. **Concentrate promotional in-app membership offers and between:** 
1) May and August, when casual volume exceeds 175K–323K monthly rides and longer average trip durations (~20 min) make single-ride pricing noticeably more expensive than an annual pass. And 2) on Fridays through Sundays (when casual volume reaches 5,885–7,595 daily rides), specifically between  12:00 PM and 5:00 PM on Fridays through Sundays, when casual engagement reaches its highest hourly density. highlighting cost savings for repeat weekend riders or offering a discounted Weekend Rider Pass as a stepping stone to full annual membership.

2.**Target Midday Casual Riders long and short rides with Day-Pass & Membership Savings Prompts:** casual rides average 22–24+ minutes between 10:00 AM and 2:00 PM—who take short rides (<15 minutes) between 6:00–9:00 AM or 4:00–7:00 PM on weekdays, displaying real-time cost comparisons at checkout, can convert them into day-pass or annual subscribers.

**Bundle Bikes type users into Annual Membership :** E-Bike Fee Discounts Promotions: Since 65.2% of casual volume already happens on electric bikes, highlighting reduced per-minute e-bike rates (or free e-bike minutes) for annual members directly targets casual riders' primary usage habit.Promote Classic-Bike Day Passes for Leisure Riders: For casual riders taking long 26-minute classic-bike trips, advertise flat-rate day or weekend classic-bike passes to encourage repeat usage. -->



