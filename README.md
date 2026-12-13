# Apple App Store Analysis with SQL

A SQL project that explores a dataset of Apple App Store apps to answer practical business questions: *Which genres are crowded? Do paid apps get better ratings than free ones? Do more supported languages or longer descriptions go with higher ratings? Which apps lead each genre?*

All analysis is done in **SQL** (SQLite syntax) with no extra code: data validation, aggregation, `CASE` bucketing, joins, `UNION ALL` and window functions.

## Project Overview

| | |
|---|---|
| **Goal** | Use SQL to find what is associated with higher app ratings and where the opportunities are |
| **Data** | `AppleStore` table (app details and ratings) + four `appleStore_description` tables (app descriptions) |
| **Database** | SQLite (e.g. DB Browser for SQLite), version 3.25 or later for window functions |
| **SQL skills shown** | `UNION ALL`, `COUNT(DISTINCT)`, `GROUP BY`, `CASE WHEN`, `JOIN`, subqueries, `RANK() OVER (PARTITION BY ...)` |

## Questions Answered

| # | Question | Technique |
|---|---|---|
| 1 | Combine the four description tables into one | `CREATE TABLE ... AS` + `UNION ALL` |
| 2 | Do both tables cover the same number of unique apps? | `COUNT(DISTINCT id)` |
| 3 | Are there missing values in key fields? | `WHERE ... IS NULL` |
| 4 | How many apps are in each genre? | `GROUP BY` + `ORDER BY` |
| 5 | What is the range and average of user ratings? | `MIN`, `MAX`, `AVG` |
| 6 | Do paid apps have higher ratings than free apps? | `CASE WHEN price > 0` |
| 7 | Do apps with more supported languages rate higher? | `CASE` buckets (`<10`, `10-30`, `>30`) |
| 8 | Which genres have the lowest average ratings? | `ORDER BY ... ASC LIMIT 10` |
| 9 | Does description length relate to rating? | `JOIN` + `CASE` buckets on `LENGTH()` |
| 10 | What is the top-rated app in each genre? | `RANK() OVER (PARTITION BY prime_genre ...)` |

Each query is explained in [`reports/project_report.md`](reports/project_report.md).

## Project Structure

```
apple-store-sql-analysis/
├── README.md
├── LICENSE
├── .gitignore
├── sql/
│   └── applestoreAnalysis.sql      # all queries (unchanged)
├── data/
│   ├── raw/                        # put the source CSV files here
│   └── README.md                   # tables, columns used, import steps
├── visuals/                        # screenshots of query results
└── reports/
    └── project_report.md           # query-by-query documentation and results
```

## Getting Started

1. Install [DB Browser for SQLite](https://sqlitebrowser.org/) (or any SQLite 3.25+ client).
2. Get the dataset (see [`data/README.md`](data/README.md)) and import the five CSV files as tables named `AppleStore`, `appleStore_description1`, `appleStore_description2`, `appleStore_description3` and `appleStore_description4`.
3. Open `sql/applestoreAnalysis.sql` in the *Execute SQL* tab.
4. Run the queries **one at a time**: select a query and press `Ctrl + Enter`. The statements in the file are not separated by semicolons, so running the whole file in one go will fail.
5. Run the `CREATE TABLE apple_store_description_combined` statement first, because queries 2, 3 and 9 depend on it.

## Results

Add your findings here after running the queries, for example:

| Question | Result |
|---|---|
| Most crowded genre | _…_ |
| Average rating, paid vs free | _…_ |
| Rating by number of languages | _…_ |
| Lowest-rated genres | _…_ |
| Rating by description length | _…_ |

Screenshots of the result grids can go in [`visuals/`](visuals/) and be linked here.

## Notes & Limitations

- The queries compare **average ratings between groups**; that shows association, not cause and effect (for example, paid and free apps differ in many other ways).
- In the language bucket query, the last label reads `'<30 languages'` but it covers apps with **more than** 30 languages.
- If apps without ratings are stored as `0`, they pull averages down; worth checking before drawing conclusions.
- If two apps tie on both rating and total rating count, the "top app per genre" query returns both.

More detail is in the [report](reports/project_report.md).

## Possible Next Steps

- Add `Free`/`Paid` and language buckets together to compare combinations
- Exclude apps with no ratings and compare the results
- Analyse rating counts, app size and content rating
- Visualise the results in Power BI / Tableau / Excel
- Wrap repeated logic into views

## License

Released under the [MIT License](LICENSE).

## Author

**[Your Name]** · [LinkedIn](https://www.linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)
