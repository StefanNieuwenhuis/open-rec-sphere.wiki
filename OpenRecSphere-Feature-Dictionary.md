# 🧾 OpenRecSphere Feature Dictionary

This document lists all features used in the OpenRecSphere project, including both raw fields from the Expedia dataset and engineered fields derived during exploratory analysis and preprocessing.

## 1. Raw Features (from [Expedia dataset description](https://www.kaggle.com/competitions/expedia-hotel-recommendations/data))

| Column name |	Description	Data | type |
|-------------|------------------|------|
| date_time |	Timestamp |	string |
| site_name |	ID of the Expedia point of sale (i.e. Expedia.com, Expedia.co.uk, Expedia.co.jp, ...) |	int |
| posa_continent |	ID of continent associated with site_name |	int |
| user_location_country |	The ID of the country the customer is located |	int |
| user_location_region |	The ID of the region the customer is located |	int |
| user_location_city |	The ID of the city the customer is located |	int |
| orig_destination_distance |	Physical distance between a hotel and a customer at the time of search. A null means the distance could not be calculated |	double |
| user_id |	ID of user |	int |
| is_mobile |	1 when a user connected from a mobile device, 0 otherwise |	tinyint |
| is_package |	1 if the click/booking was generated as a part of a package (i.e. combined with a flight), 0 otherwise |	int |
| channel |	ID of a marketing channel |	int |
| srch_ci |	Checkin date	string |
| srch_co |	Checkout date	string |
| srch_adults_cnt |	The number of adults specified in the hotel room |	int |
| srch_children_cnt |	The number of (extra occupancy) children specified in the hotel room |	int |
| srch_rm_cnt |	The number of hotel rooms specified in the search |	int |
| srch_destination_id |	ID of the destination where the hotel search was performed |	int |
| srch_destination_type_id |	Type of destination |	int |
| hotel_continent |	Hotel continent |	int |
| hotel_country |	Hotel country |	int |
| hotel_market |	Hotel market |	int |
| is_booking |	1 if a booking, 0 if a click |	tinyint |
| cnt |	Numer of similar events in the context of the same user session |	bigint |
| hotel_cluster |	ID of a hotel cluster |	int |

## 2. Engineered Features

| Column | Description |
|--------|-------------|
| `search_year` | Extracted from `date_time` — year of search |
| `search_month` | Extracted from `date_time` — month of search |
| `search_weekday` | Extracted from `date_time` — day of week of search (0=Mon) |
| `search_hour` | Extracted from `date_time` — hour of search (0–23) |
| `booking_window` | Days between search and check-in → `srch_ci - date_time` (in days) |
| `normalized_booking_window` | Same as `booking_window`, but clipped to [0, 365] for plotting |
| `trip_duration` | Length of stay in days → `srch_co - srch_ci` |
| `checkin_day` | Day of week for `srch_ci` (0=Monday, 6=Sunday) |
| `is_weekday_checkin` | True if check-in on Mon–Fri |
| `trip_type` | `business` or `leisure` inferred from heuristics based on trip duration, check-in day, and children count |
| `is_booking_window_outlier` | Flag for booking windows < 0 or > 365 days |
| `is_trip_duration_outlier` | Flag for stay lengths that are unrealistic (e.g., <1 or >30 days) |


## 🏗️ 3. Planned Features (Upcoming)

| Feature | Purpose |
|---------|---------|
| `user_booking_freq` | Frequency of bookings per user — for personalization |
| `hotel_popularity_score` | Hotel cluster popularity — for smoothing/cold-start |
| `destination_vector_cluster` | Cluster ID from PCA/KMeans on `destinations.csv` vectors |
| `session_behavior_type` | Potential future classification: intent signals from session shape |


## 🧠 Notes

- All engineered features are added via reproducible utility functions in `eda_dataset_utils.py`
- Features are added to both raw (`df_train`) and cleaned (`df_clean`) DataFrames as needed
- Some features (like `trip_type`) are heuristics and not ground-truth

> This dictionary will continue to evolve as the project scales into modeling, evaluation, and serving.
