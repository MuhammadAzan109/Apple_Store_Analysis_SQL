# Project Report: Apple App Store SQL Analysis

## 1. Objective

Use SQL to validate an Apple App Store dataset and explore which app characteristics are associated with higher user ratings, so that a developer or product team could decide what kind of app to build and where competition is lowest.

## 2. Data

| Table | Purpose |
|---|---|
| `AppleStore` | One row per app: id, name, price, user rating, genre, number of supported languages, rating counts, and more |
| `appleStore_description1` to `appleStore_description4` | The app descriptions, split across four tables |
| `apple_store_description_combined` | **Created by the script:** the four description tables stacked into one |

Columns used by the queries: `id`, `track_name`, `price`, `user_rating`, `prime_genre`, `lang_num`, `rating_count_tot` (in `AppleStore`) and `id`, `app_desc` (in the description tables). See [`data/README.md`](../data/README.md).

## 3. Query-by-Query Documentation

All queries are in [`sql/applestoreAnalysis.sql`](../sql/applestoreAnalysis.sql).

### Step 1: Combine the description tables

```sql
CREATE TABLE apple_store_description_combined AS
SELECT * FROM appleStore_description1
UNION ALL SELECT * FROM appleStore_description2
UNION ALL SELECT * FROM appleStore_description3
UNION ALL SELECT * FROM appleStore_description4
```

`UNION ALL` stacks the four tables without removing rows, giving one table that can be joined to `AppleStore`.

### Step 2: Data checks

| Query | What it checks |
|---|---|
| `COUNT(DISTINCT id)` on `AppleStore` and on the combined table | Both tables should contain the same number of unique apps, so the join in Step 9 will not lose or duplicate apps |
| `COUNT(*)` where `track_name`, `user_rating` or `prime_genre` is null | Missing values in the key fields of `AppleStore` |
| `COUNT(*)` where `app_desc` is null | Missing descriptions in the combined table |

### Step 3: Exploratory analysis

**3.1 Apps per genre**

```sql
SELECT prime_genre, COUNT(*) AS numApps
FROM AppleStore GROUP BY prime_genre ORDER BY numApps DESC
```

Shows which genres are the most crowded (high competition) and which are small.

**3.2 Rating overview**

```sql
SELECT MIN(user_rating), MAX(user_rating), AVG(user_rating) FROM AppleStore
```

Gives the lowest, highest and average rating for context.

### Step 4: Questions about ratings

**4.1 Paid vs free apps**: a `CASE` expression labels each app `Paid` (price > 0) or `Free` and averages the rating of each group.

**4.2 Number of supported languages**: apps are bucketed into fewer than 10 languages, 10 to 30 languages, and more than 30 languages, and the average rating is compared across buckets (sorted from highest to lowest).

**4.3 Lowest-rated genres**: average rating per genre sorted ascending, limited to 10. These genres have the most room for a better app.

**4.4 Description length**: joins `AppleStore` to the combined description table on `id`, buckets the description length (`< 500` characters = Short, `500 to 1000` = medium, longer = Long) and averages the rating per bucket.

### Step 5: Top app in every genre

```sql
SELECT prime_genre, track_name, user_rating
FROM (
  SELECT prime_genre, track_name, user_rating,
         RANK() OVER (PARTITION BY prime_genre
                      ORDER BY user_rating DESC, rating_count_tot DESC) AS rank
  FROM AppleStore
) AS a
WHERE a.rank = 1
```

A window function ranks the apps inside each genre by rating, using the total number of ratings as a tie-breaker, and the outer query keeps only rank 1.

## 4. Results

_Add your results from running the queries here._

| Analysis | Output |
|---|---|
| Unique apps in `AppleStore` / combined descriptions | _…_ / _…_ |
| Missing values found | _…_ |
| Genre with most apps | _…_ |
| Rating min / max / average | _…_ |
| Average rating: Paid vs Free | _…_ vs _…_ |
| Average rating by language bucket | _…_ |
| Lowest-rated genres | _…_ |
| Average rating by description length | _…_ |

Add screenshots of the result grids to `visuals/` and embed them, for example `![Paid vs free](../visuals/paid_vs_free.png)`.

## 5. Notes and Limitations

1. **Run query by query.** The statements are not terminated with semicolons, so executing the whole file at once fails with a syntax error. Select and run each query individually, or add semicolons to run it as a script.
2. **Run Step 1 first.** The data checks and the description-length query use `apple_store_description_combined`, which the first statement creates.
3. **Mislabelled bucket.** In the language query the last `CASE` branch is labelled `'<30 languages'` but represents apps with more than 30 languages (a likely typo for `'>30 languages'`). The other labels also contain the spelling `langauges`.
4. **Zero ratings.** If unrated apps are stored with `user_rating = 0`, they lower the averages in every group. Filtering them out and re-running would show whether the conclusions change.
5. **Averages are not correlations.** Comments in the script say "check if there is correlation", but the queries compare group averages. They show association only.
6. **Ties.** `RANK()` returns every app that ties for first place, so a genre can appear more than once.
7. **Dialect.** Written for SQLite; window functions need version 3.25 or later. Other databases (MySQL, PostgreSQL) support the same constructs but may need small syntax changes.

## 6. Conclusions

_Add your conclusions after reviewing the results._ The queries are set up to support recommendations such as which genre is least competitive, whether charging for an app or adding languages relates to rating, and which apps set the benchmark in each genre.

## 7. Next Steps

- Remove unrated apps and re-run the comparisons.
- Combine factors (price type × language bucket × genre).
- Add rating counts, content rating and app size to the analysis.
- Create views for the combined tables and repeated `CASE` logic.
- Present the results in a dashboard.
