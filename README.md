# Global Airbnb Market & Listing Analysis

An interactive Power BI project exploring Airbnb listings, host characteristics, room types, pricing patterns, ratings, and review activity across 10 global cities.

## Dashboard Preview

### 1. Overview
![Airbnb Overview Dashboard](Dashboard_and_Data_Model/Overview.png)

### 2. Listings & Hosts
![Airbnb Listings and Hosts Dashboard](Dashboard_and_Data_Model/Listings%20%26%20Hosts.png)

### 3. Ratings & Reviews
![Airbnb Ratings and Reviews Dashboard](Dashboard_and_Data_Model/Ratings%20%26%20Reviews.png)

### 4. Data Model
![Airbnb Data Model](Dashboard_and_Data_Model/Data%20Model.png)

## Project Overview

The goal of this project is to explore Airbnb listing and review data and present useful market-level insights through an interactive Power BI report.

The report is organized into three analytical pages:

- **Overview:** high-level listing, host, property-type, and review metrics, along with listing trends by host joining year.
- **Listings & Hosts:** instant-bookable listings, room-type pricing, Superhost distribution, and host profile/identity verification.
- **Ratings & Reviews:** city-level rating comparisons and monthly review trends.

## Business Questions

This report explores questions such as:

1. How are listings distributed across the selected cities?
2. How do listing counts vary by host joining year?
3. What is the distribution of instant-bookable listings?
4. How do average listed prices vary by room type?
5. How many hosts are Superhosts?
6. What share of hosts have profile pictures and verified identities?
7. How do listing ratings differ across cities?
8. How does review activity vary by month?

## Key Metrics

The current report displays the following headline metrics:

| Metric | Value shown in report |
|---|---:|
| Total listings | 279,712 |
| Cities covered | 10 |
| Total hosts | 182,024 |
| Property types | 144 |
| Total reviews | 5,372,983 |

*These values reflect the current report and may change as the dataset or report is updated.*

## Tools & Technologies

- **Power BI Desktop** – report development and interactive visualizations
- **Power Query** – data preparation and transformation
- **DAX** – measures and analytical calculations
- **Data modeling** – relationship between listing-level and review-level data

## Data Model

The current model contains two tables:

| Table | Description | Grain |
|---|---|---|
| `Listings` | Listing, property, host, price, and rating attributes | One row per listing (to be validated against the source data) |
| `Reviews` | Review ID, listing ID, review date, and reviewer ID | One row per review (to be validated against the source data) |

The tables are related using `listing_id` in a one-to-many relationship:

`Listings[listing_id]` **(1) → (*)** `Reviews[listing_id]`

The data dictionary files are stored in the `data/` folder.

## Repository Structure

```text
Airbnb-Global_Listing_Analysis/
│
├── data/
│   ├── Listings_data_dictionary.csv
│   └── Reviews_data_dictionary.csv
│
├── assets/
│
├── Dashboard_and_Data_Model/
│   ├── Overview.png
│   ├── Listings & Hosts.png
│   ├── Rating & Reviews.png
│   └── Data Model.png
│
└── README.md
```

## Download the Power BI Report

The `.pbix` file is hosted on Google Drive because of GitHub's individual file size limit.

**[View / Download Airbnb Power BI Report](https://drive.google.com/file/d/1uKbmAzFe7437lwdFX-hiMQffaOpgzHFp/view?usp=sharing)**

If access is restricted, request access or update the Google Drive sharing setting to **Anyone with the link – Viewer**.

## Notes & Current Limitations

- The trend visual uses `host_since` (the date a host joined Airbnb). It should therefore be interpreted as listings grouped by host joining year, not as the confirmed date listings were created.
- The source data dictionary describes `price` as being in each country's currency. Cross-country price comparisons should not be treated as directly comparable until prices are converted to a common currency.
- The report focuses on listings, hosts, ratings, and reviews. The supplied fields do not establish booking revenue, occupancy, or cancellation performance.
- Further validation and improvements to the data model, measures, and report are planned.

## Future Improvements

- Validate uniqueness and granularity of listing and review IDs.
- Add a dedicated date table for time-based analysis.
- Standardize currencies before comparing prices across countries.
- Review and document DAX measures.
- Add further host-performance and listing-quality analysis.
- Improve report navigation, filtering, and analytical storytelling.

## Author

**Mohd Zain**

- GitHub: [MohdZainData](https://github.com/MohdZainData)
- LinkedIn: [dev-mohdzain](https://www.linkedin.com/in/dev-mohdzain/)
