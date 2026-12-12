# bristol_airbnb_sql

# Bristol Airbnb Pricing Analysis (SQL)

A SQL and Python project looking at Airbnb prices across Bristol using Inside Airbnb data (Dec 2026).

Used SQLite (SQL) and Python (pandas, matplotlib) in Jupyter.

## What I did
Cleaned 2,946 raw listings by dropping 638 with missing prices and 11 outliers over £1,000, leaving 2,297 listings. Queried the data in SQL using GROUP BY, HAVING and CASE WHEN.

## What I found

**Room types**
Entire homes/flats average £173/night (1,671 listings) compared to £67.50/night for private rooms (614 listings).

*Most expensive areas (20+ listings)**
Redland (£184), Avonmouth & Lawrence Weston (£182), Stoke Bishop (£179), Hotwells & Harbourside (£176), and Clifton (£168).

![Top Bristol Neighbourhoods](bristol_top_neighbourhoods.png)

**Reviews vs price**
Cheaper listings get way more bookings and reviews:
- 1-10 reviews: £162.90 avg (584 listings)
- 11-50 reviews: £144.30 avg (716 listings)
- 51+ reviews: £130.40 avg (761 listings)
- 0 reviews: £144.90 avg (236 listings)

![Price by Review Count](bristol_price_by_reviews.png)

## Files
- `Bristol_airbnb_prjext` - notebook with the SQL queries and charts
- `bristol_top_neighbourhoods.png`
- `bristol_price_by_reviews.png`

Data from Inside Airbnb (Bristol, Dec 2026).
