# CodeAlpha_DataVisualization

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alizehengr/CodeAlpha_DataVisualization/blob/main/Data_Visualization.ipynb)

Data visualization of 1,000 books scraped from [books.toscrape.com](https://books.toscrape.com).
Built for the **CodeAlpha Data Analytics Internship, Task 3**.

## Project overview

This project turns the book data from my earlier tasks into charts and a dashboard that show how prices and star ratings are distributed, and whether the two are related. All charts are displayed in the notebook `Data_Visualization.ipynb`.

- Task 1: [CodeAlpha_webscraping](https://github.com/alizehengr/CodeAlpha_webscraping) collected the data
- Task 2: [CodeAlpha_EDA](https://github.com/alizehengr/CodeAlpha_EDA) explored and tested it
- Task 3 (this repo): visualizes it

## Dataset

| Item | Detail |
|------|--------|
| File | `books.csv` |
| Size | 1,000 rows x 5 columns |
| Source | Scraped from books.toscrape.com |

| Column | Description |
|--------|-------------|
| `title` | Full book title |
| `price_gbp` | Price in British pounds |
| `rating` | Star rating (One to Five) |
| `stock` | Availability text |
| `link` | URL to the book page |

Extra columns created in the notebook: `rating_num` (rating as 1 to 5) and `price_band` (Under £20, £20-30, £30-40, £40-50, Over £50).

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn

## Charts in the notebook

| # | Chart | Type | What it shows |
|---|-------|------|---------------|
| 1 | Price distribution | Histogram + KDE | Typical price and spread, with mean and median lines |
| 2 | Books by star rating | Bar chart | How many books have each rating |
| 3 | Price by rating | Box plot | Whether price differs between ratings |
| 4 | Price vs rating | Scatter + trend line | Strength of the price-rating relationship |
| 5 | Average price by rating | Bar chart | Mean price for each rating |
| 6 | Share of books by price band | Pie chart | How books split across price ranges |
| 7 | Price band x rating | Heatmap | Book counts for every band and rating pair |
| 8 | Top 10 most expensive books | Horizontal bar | Highest priced titles |
| 9 | 10 cheapest 5-star books | Horizontal bar | Best value picks |
| 10 | Dashboard | 2x2 grid | Four key charts on one page |

## Key insights

| Insight | Evidence |
|---------|----------|
| Prices are spread evenly across the range | Mean £35.07, median £35.98, range £10.00 to £59.99 |
| Each £10 price band holds about 20% of the books | 196 under £20, 207 at £20-30, 194 at £30-40, 205 at £40-50, 198 over £50 |
| Ratings are fairly balanced | 1 star is most common (226 books), 4 stars the least (179 books) |
| Price barely changes with rating | Average price runs from £34.56 (1 star) to £36.09 (4 stars), correlation r = 0.03 |
| The most expensive books cost about £60 | "The Perfect Play (Play by Play #1)" is highest at £59.99 |

## Conclusion

The visuals show a catalogue priced almost uniformly between £10 and £60, with ratings spread fairly evenly and no meaningful link between a book's price and its star rating. Higher-priced books are not rated any better, so a reader cannot judge quality from price in this dataset. This is a practice website, so these patterns most likely reflect how its sample data was generated rather than real customer behaviour.

## Repository contents

| File | Description |
|------|-------------|
| `Data_Visualization.ipynb` | Full notebook with code and chart outputs |
| `books.csv` | Scraped dataset (1,000 books) |
| `README.md` | Project documentation |

## How to run

1. Click the **Open in Colab** badge above.
2. Upload `books.csv` to the Colab session (folder icon in the left sidebar), or run the scraping cell first.
3. Run all cells to display the charts.

## Author

Alizeh Asif: [LinkedIn](https://linkedin.com/in/alizeh-asif-61616b449)

*Completed as part of the CodeAlpha Data Analytics Internship.*
