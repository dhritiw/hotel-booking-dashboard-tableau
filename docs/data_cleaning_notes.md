# Data Cleaning Notes

## Files Used

Raw dataset:

```text
data/raw/hotel_booking.csv
```

Cleaned dataset:

```text
data/processed/clean_HotelBookin_data.csv
```

Cleaning notebook:

```text
notebooks/hotel_data_cleaning.ipynb
```

## Dataset Shape

| Dataset | Rows | Columns |
|---|---:|---:|
| Raw dataset | 119390 | 21 |
| Cleaned dataset | 118683 | 19 |

## Raw Dataset Columns

- hotel
- is_canceled
- lead_time
- arrival_date_month
- arrival_date_day_of_month
- stays_in_weekend_nights
- stays_in_week_nights
- country
- market_segment
- is_repeated_guest
- previous_cancellations
- previous_bookings_not_canceled
- assigned_room_type
- booking_changes
- agent
- company
- days_in_waiting_list
- customer_type
- avg_daily_rate
- reservation_status
- reservation_status_date

## Cleaned Dataset Columns

- hotel
- is_canceled
- lead_time
- arrival_date_month
- arrival_date_day_of_month
- stays_in_weekend_nights
- stays_in_week_nights
- country
- market_segment
- is_repeated_guest
- previous_cancellations
- previous_bookings_not_canceled
- assigned_room_type
- booking_changes
- days_in_waiting_list
- customer_type
- avg_daily_rate
- reservation_status
- reservation_status_date

## Cleaning Workflow

The uploaded Jupyter notebook contains the data cleaning process used to prepare the hotel booking data for Tableau.

Common hotel booking data cleaning steps may include:

- Checking missing values
- Handling null values
- Removing duplicates where required
- Standardising column names
- Converting data types
- Preparing cancellation-related fields
- Exporting a cleaned CSV for Tableau

## Notebook-Derived Notes

- Code step: df.isnull().sum()
- Code step: if 'company' in df.columns and 'agent' in df.columns:     df.drop(['company' , 'agent'], axis = 1, inplace = True)
- Code step: df.isnull().sum()
- Code step: df.dropna(inplace=True)
- Code step: df.isnull().sum()
- Code step: df.to_csv('clean_HotelBookin_data.csv',index=False)
