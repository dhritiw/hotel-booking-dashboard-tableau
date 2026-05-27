# Hotel Booking Dashboard - Tableau Project

## Project Overview

This project presents a **Hotel Booking Dashboard** built in Tableau to analyse booking cancellations, customer behaviour, hotel type performance, market segment trends, room type patterns, and country-level cancellation distribution.

The project includes raw booking data, a cleaned dataset, a Jupyter notebook for data cleaning, a Tableau workbook, and an exported dashboard PDF for easy review on GitHub.

## Recommended Repository Name

```text
hotel-booking-dashboard-tableau
```

## Project Objective

The main objective of this project was to:

- Clean and prepare hotel booking data for analysis
- Analyse hotel booking cancellation patterns
- Compare cancellation behaviour across city hotels and resort hotels
- Identify cancellation trends by month, customer type, market segment, and room type
- Build an interactive Tableau dashboard for business decision-making
- Improve visibility into booking risk and customer behaviour

## Tools Used

- Tableau
- Python
- Jupyter Notebook
- Pandas
- CSV data processing
- Data cleaning
- Data visualisation

## Dataset

The repository contains two datasets:

| Dataset | Location | Rows | Columns |
|---|---|---:|---:|
| Raw hotel booking data | `data/raw/hotel_booking.csv` | 119390 | 21 |
| Cleaned hotel booking data | `data/processed/clean_HotelBookin_data.csv` | 118683 | 19 |

## Key Dashboard Insights

The dashboard includes visuals for:

- Cancellation count by month
- Average cancellation rate by hotel type
- Average cancellation rate by customer type
- Average cancellation rate by market segment
- Average rent and cancellation rate by room type
- Customer stays across week and weekend nights
- Country-level cancellation distribution on a map

## Dashboard Preview

The exported dashboard is available here:

```text
dashboard-preview/Dashboard 1.pdf
```

![Hotel Booking Dashboard Preview](dashboard-preview/hotel_booking_dashboard_preview.png)

## Tableau Workbook

The Tableau workbook is included here:

```text
tableau-workbook/HotelBooking_Dashboard.twb
```

## Data Cleaning Notebook

The data cleaning notebook is included here:

```text
notebooks/hotel_data_cleaning.ipynb
```

## Tableau Workbook Inventory

### Dashboards Identified

- Dashboard 1

### Worksheets Identified

- Sheet 1
- Sheet 2
- Sheet 3
- Sheet 4
- Sheet 5
- Sheet 6
- Sheet 7
- Sheet 8

### Data Sources Identified

- clean_HotelBookin_data

## Repository Structure

```text
hotel-booking-dashboard-tableau/
│
├── data/
│   ├── raw/
│   │   └── hotel_booking.csv
│   └── processed/
│       └── clean_HotelBookin_data.csv
│
├── notebooks/
│   └── hotel_data_cleaning.ipynb
│
├── tableau-workbook/
│   └── HotelBooking_Dashboard.twb
│
├── dashboard-preview/
│   ├── Dashboard 1.pdf
│   └── hotel_booking_dashboard_preview.png
│
├── docs/
│   ├── dashboard_summary.md
│   ├── data_cleaning_notes.md
│   ├── workbook_inventory.md
│   └── how_to_open_tableau_project.md
│
├── README.md
├── .gitignore
└── LICENSE
```

## How to Open the Project

1. Download or clone this repository.
2. Open Tableau Desktop or Tableau Public.
3. Open:

```text
tableau-workbook/HotelBooking_Dashboard.twb
```

4. If Tableau asks for the data source, reconnect it to:

```text
data/processed/clean_HotelBookin_data.csv
```

5. Review the dashboard export in:

```text
dashboard-preview/Dashboard 1.pdf
```

## Skills Demonstrated

- Tableau dashboard development
- Data cleaning using Python
- Jupyter Notebook workflow
- Cancellation analysis
- Customer segmentation analysis
- Market segment analysis
- Map-based visualisation
- Business intelligence reporting
- Visual storytelling for hospitality data

## Author

Dhriti  
MSc Management, Imperial College London  
BE Information Science and Engineering  
Founder, Wooziee
