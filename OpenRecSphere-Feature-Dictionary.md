<html><head></head><body><h1>🧾 OpenRecSphere Feature Dictionary</h1>
<p>This document lists all features used in the OpenRecSphere project, including both raw fields from the Expedia dataset and engineered fields derived during exploratory analysis and preprocessing.</p>

<h2>1. Raw Features (from <code inline="">train.csv</code>)</h2>

Column | Description
-- | --
date_time | Timestamp of search action (UTC)
site_name | ID of Expedia's point-of-sale website (e.g., .com, .co.uk)
posa_continent | Continent ID associated with site_name
user_location_country | Country ID of user location
user_location_region | Region ID of user location
user_location_city | City ID of user location
orig_destination_distance | Distance between user and hotel (NaN if unknown)
user_id | Unique user ID
is_mobile | 1 if accessed via mobile, else 0
is_package | 1 if booking was part of a package (e.g. flight+hotel)
channel | Marketing channel ID
srch_ci | Check-in date
srch_co | Check-out date
srch_adults_cnt | Number of adults in booking
srch_children_cnt | Number of children in booking
srch_rm_cnt | Number of rooms requested
srch_destination_id | Destination ID where search was performed
srch_destination_type_id | Type of destination (e.g., city, resort)
hotel_continent | Continent where hotel is located
hotel_country | Country where hotel is located
hotel_market | Market ID of hotel location
is_booking | 1 if a booking occurred, 0 if only a click
cnt | Count of similar events in session
hotel_cluster | ID of hotel cluster (target label)


<h2>Notes</h2>
<ul>
<li>
<p>All engineered features are added via reproducible utility functions in <code inline="">eda_dataset_utils.py</code></p>
</li>
<li>
<p>Features are added to both raw (<code inline="">df_train</code>) and cleaned (<code inline="">df_clean</code>) DataFrames as needed</p>
</li>
<li>
<p>Some features (like <code inline="">trip_type</code>) are heuristics and not ground-truth</p>
</li>
</ul>
<blockquote>
<p>This dictionary will continue to evolve as the project scales into modeling, evaluation, and serving.</p>
</blockquote></body></html>