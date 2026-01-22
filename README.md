# Cyclistic Bike-Share Analysis
### Google Data Analytics Capstone Project

---

## 🚲 Project Overview
This case study is the capstone project for the **Google Data Analytics Professional Certificate**. I am playing the role of a junior data analyst working for **Cyclistic**, a fictional bike-share company in Chicago. 

The director of marketing believes the company’s future success depends on maximizing the number of annual memberships. My goal is to understand how **annual members** and **casual riders** use Cyclistic bikes differently to help design a new marketing strategy to convert casual riders into annual members.

---

## 🔗 Project Links
- **Interactive Notebook:** [View on Kaggle](https://www.kaggle.com/code/ektamangar/cyclistic-google-data-analytics-case-study)
- **Data Source:** [Cyclistic Historical Trip Data](https://divvy-tripdata.s3.amazonaws.com/index.html) (Provided by Motivate International Inc.)

---

## 📊 Business Task
Analyze historical bike trip data to identify trends and behavioral differences between casual riders and annual members.

---

## 🛠️ Tools Used
- **Python** (Data Cleaning, manipulation & Analysis)
- **Pandas & NumPy** (for data processing)
- **Matplotlib & Seaborn** (Data Visualization)
- **Kaggle Notebooks** (for workflow and reproducibility)

---

## 📈 Key Insights
- **Membership patterns:** Annual members (64.5%) dominate ride volume with consistent short trips, while casual riders take longer rides (~20 min) especially on weekends.
- **Seasonal trends:** Both groups are most active in the summer, but casual ridership drops more significantly during winter months compared to steady member usage. Casual rides peak **on weekends**; member peaks align with **weekday commuting hours**.
- **Bike preference:** Both riders prefer **electric bikes (~63–65%)** over classic bikes.
- **Station usage:** Top start and end locations are identical for both groups, revealing high-traffic hubs.
- **Trip type:** Members take more one-way trips, while casual riders have a higher percentage of round trips.

---

## 💡 Top Recommendations
- **Weekend Conversion Package:** Target casual riders during weekends and summers with special offers to convert them to annual members.  
- **High-Traffic Conversion Zones:** Focus promotional efforts at the most frequently used stations.  
- **Electric Bike Incentives:** Offer membership benefits tied to electric bike usage, which is preferred by most riders.

---

## 📁 Data Structure
The analysis used 12 months of data (2024-2025).
Each row in the dataset represents a single bike trip. Core columns include:

| Column Name | Description                                               |
|-------------|-----------------------------------------------------------|
| `ride_id`   | Unique identifier for each trip                           |
| `rideable_type` | Type of bike (electric or classic)                    |
| `started_at` | Start timestamp of the ride                              |
| `ended_at`   | End timestamp of the ride                                |
| `start_station_name` | Name of the station where the ride began        |
| `start_station_id` | ID of the start station          |
| `end_station_name` | Name of the end station         |
| `end_station_id` | ID of the end station           |
| `start_lat` | Latitude coordinate of ride start                         |
| `start_lng` | Longitude coordinate of ride start                        |
| `end_lat`   | Latitude coordinate of ride end                           |
| `end_lng`   | Longitude coordinate of ride end                          |
| `member_casual` | Rider type: `member` (annual) or `casual`           |

Additional features like `ride_length_sec`, `ride_length_min`, `hour`, `day_of_week`, and `month` were created during preprocessing.

---

## 🧹 Data Cleaning Summary

- Verified schema, data types, and missing values  
- Handled nulls by filling or removing based on context  
- Derived new features like ride duration, hour, day_of_week, and month  
- Checked coordinate ranges to ensure rides are within Chicago area

---

## 📌 Notes

- The raw dataset is *not* included due to licensing restrictions.  
- Please follow the link above to download the original source data if needed.

---

## 📬 Contact

For questions or feedback, feel free to connect:

* **Ekta Mangar** – Data Analyst & Project Author

---
