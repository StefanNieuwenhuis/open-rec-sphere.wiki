# 📖 Trip Type Heuristics: Business vs Leisure Travel

This note documents the rationale, sources, and assumptions behind the trip type classification used in the OpenRecSphere project. It supports the `trip_type` feature derived during EDA.


## 🎯 Goal

To classify each hotel search session as either **business** or **leisure travel**, based on behavioral features in the Expedia dataset.

Since no ground-truth labels exist for trip type, we use **domain-informed heuristics** derived from industry reports, academic research, and observed travel behavior.


## 🧠 Heuristic Definition (v1)

```python
def infer_trip_type(row):
    if row['trip_duration'] <= 3 and row['is_weekday_checkin'] and row['srch_children_cnt'] == 0:
        return 'business'
    return 'leisure'
```

This rule assumes:

- Short stays (≤3 nights)
- Weekday check-ins (Mon–Thu)
- No children in party

These are typical signals of business travel.

## 📚 Supporting Sources & References

### 1. **Expedia Group Media Solutions (2020-2022)**

[https://advertising.expedia.com/resources/research-reports](https://advertising.expedia.com/resources/research-reports)\
Expedia's travel behavior reports consistently describe:

- Longer booking windows and stays for leisure travel
- Shorter stays and last-minute booking behavior for business travelers

### 2. **Booking.com Industry Insights**

- Booking trends suggest business travelers book for Mon–Wed, stay for ≤3 nights
- Leisure users more often book around holidays or weekends

### 3. **Academic Papers**

- *Learning to Rank Hotel Search Results* (SIGIR, Expedia Group, 2018)
- *Session-based Recommendation with Temporal Context* (RecSys 2020)
- *User Intent Prediction in E-commerce* (KDD 2021)

These emphasize temporal features (duration, day of week) and contextual features (device, party size, session length) as strong indicators of intent.

### 4. **Travel Industry Benchmarks**

- **Deloitte Travel Surveys** (2020-2022)
- **STR Global Occupancy Reports**: business travel peaks mid-week

## 🚧 Limitations

- These heuristics are **not ground-truth**: they're probabilistic assumptions.
- They do not account for blended travel or remote work patterns.
- Misclassification is expected — but tolerable for the purpose of **segmentation and feature enrichment**, not hard labeling.

## ✅ Usage in OpenRecSphere

We use `trip_type` to:

- Enrich EDA visualizations
- Compare feature patterns (e.g., booking window, frequency)
- Potentially model separate recommenders for different traveler types

## 🔁 Future Improvements

- Include `booking_window`, `is_package`, and user historical data
- Train a classifier on labeled data (if ever available)
- Use clustering to validate heuristic groupings

> ✨ This classification improves recommendation context awareness, simulates production personalization strategies, and demonstrates domain fluency — crucial when targeting companies like Booking.com.

