# 🧾 OpenRecSphere Feature Dictionary

This document lists all features used in the OpenRecSphere project, including both raw fields from the Expedia dataset and engineered fields derived during exploratory analysis and preprocessing.

## 1. Raw Features (from `train.csv`)

| Column | Description |
|--------|-------------|
| `date_time` | Timestamp of search action (UTC) |
| `site_name` | ID of Expedia's point-of-sale website (e.g., .com, .co.uk) |
| `posa_continent` | Continent ID associated with `site_name` |
| `user_location_country` | Country ID of user location |
| `user_location_region` | Region ID of user location |
| `user_location_city` | City ID of user location |
| `orig_destination_distance` | Distance between user and hotel (NaN if unknown) |
| `user_id` | Unique user ID |
| `is_mobile` | 1 if accessed via mobile, else 0 |
| `is_package` | 1 if booking was part of a package (e.g. flight+hotel) |
| `channel` | Marketing channel ID |
| `srch_ci` | Check-in date |
| `srch_co` | Check-out date |
| `srch_adults_cnt` | Number of adults in booking |
| `srch_children_cnt` | Number of children in booking |
| `srch_rm_cnt` | Number of rooms requested |
| `srch_destination_id` | Destination ID where search was performed |
| `srch_destination_type_id` | Type of destination (e.g., city, resort) |
| `hotel_continent` | Continent where hotel is located |
| `hotel_country` | Country where hotel is located |
| `hotel_market` | Market ID of hotel location |
| `is_booking` | 1 if a booking occurred, 0 if only a click |
| `cnt` | Count of similar events in session |
| `hotel_cluster` | ID of hotel cluster (target label) |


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
