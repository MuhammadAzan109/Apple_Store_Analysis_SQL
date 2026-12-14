# Project Report: Apple App Store SQL Analysis

## 1. Project Objective

This project uses SQL to validate and explore an Apple App Store dataset, with a focus on identifying app characteristics associated with higher user ratings.

The analysis examines factors such as app genre, pricing, supported languages, and description length to understand how they relate to user ratings. The findings can help developers and product teams identify market opportunities, assess competition across app categories, and make more informed product decisions.

## 2. Dataset Overview

The project uses the following tables:

| Table | Description |
|---|---|
| `AppleStore` | Contains app-level information, including app ID, name, price, user rating, genre, supported languages, and rating counts. |
| `appleStore_description1` to `appleStore_description4` | Store app descriptions distributed across four separate tables. |
| `apple_store_description_combined` | A consolidated table created by combining the four description tables. |

**Key columns used in the analysis:**

- **AppleStore:** `id`, `track_name`, `price`, `user_rating`, `prime_genre`, `lang_num`, `rating_count_tot`
- **Description tables:** `id`, `app_desc`

For additional dataset information, refer to [`data/README.md`](../data/README.md).

## 3. SQL Analysis and Query Documentation

All SQL queries used in this project are available in [`sql/applestoreAnalysis.sql`](../sql/applestoreAnalysis.sql).

### Step 1: Consolidating App Description Tables

The four description tables are combined into a single table using `UNION ALL`.

```sql
CREATE TABLE apple_store_description_combined AS
SELECT * FROM appleStore_description1
UNION ALL SELECT * FROM appleStore_description2
UNION ALL SELECT * FROM appleStore_description3
UNION ALL SELECT * FROM appleStore_description4;
```

**Purpose:**

`UNION ALL` combines the records from all four tables while retaining every row, including duplicates. This creates a consolidated description table that can subsequently be joined with the main `AppleStore` table.

### Step 2: Data Validation and Quality Checks

Before conducting the analysis, several SQL queries are used to assess data completeness and consistency.

| Validation Query | Purpose |
|---|---|
| `COUNT(DISTINCT id)` on `AppleStore` and the combined description table | Compares the number of unique app IDs across both tables. |
| `COUNT(*)` where `track_name`, `user_rating`, or `prime_genre` is NULL | Identifies missing values in important app-level fields. |
| `COUNT(*)` where `app_desc` is NULL | Checks for missing app descriptions in the consolidated table. |

These checks help identify potential data-quality issues before performing joins and comparisons.

### Step 3: Exploratory Data Analysis

#### 3.1 App Distribution by Genre

```sql
SELECT prime_genre, COUNT(*) AS numApps
FROM AppleStore
GROUP BY prime_genre
ORDER BY numApps DESC;
```

This query calculates the number of apps in each genre and ranks genres by app count.

**Analytical purpose:**
- Identify the most populated app categories.
- Understand how apps are distributed across genres.
- Highlight categories with relatively fewer competing apps.

#### 3.2 Overall Rating Distribution

```sql
SELECT
    MIN(user_rating),
    MAX(user_rating),
    AVG(user_rating)
FROM AppleStore;
```

This query calculates the minimum, maximum, and average user ratings across the dataset.

**Analytical purpose:**

Establish an overall rating baseline that provides context for subsequent comparisons between app categories and characteristics.

### Step 4: Investigating Factors Associated with App Ratings

This section explores how selected app characteristics relate to average user ratings.

#### 4.1 Paid vs. Free Applications

A `CASE` expression classifies applications into two groups:

- **Paid:** Apps with a price greater than zero.
- **Free:** Apps with a price equal to zero.

The average user rating is then calculated for each group.

**Analytical purpose:**

Compare the average ratings of free and paid applications to investigate whether pricing status is associated with differences in user ratings.

#### 4.2 Number of Supported Languages

Applications are categorized according to their supported language counts:

| Language Category | Classification |
|---|---|
| Fewer than 10 languages | Less than 10 |
| 10–30 languages | Between 10 and 30 |
| More than 30 languages | Greater than 30 |

The average user rating is calculated for each category and sorted in descending order.

**Analytical purpose:**

Examine whether broader language support is associated with differences in average user ratings.

#### 4.3 Lowest-Rated App Genres

The average rating is calculated for each genre, with the results sorted in ascending order. The query returns the ten lowest-rated genres.

**Analytical purpose:**

Identify categories with comparatively lower average ratings and investigate whether they may present opportunities for improved user experiences or alternative product offerings.

A lower average rating alone does not establish that a genre is underserved or less competitive; further market analysis would be required.

#### 4.4 Relationship Between Description Length and Ratings

The main app table is joined with the consolidated description table using the app ID.

Description lengths are classified into three categories:

| Description Category | Character Count |
|---|---|
| Short | Fewer than 500 characters |
| Medium | 500–1,000 characters |
| Long | More than 1,000 characters |

The average user rating is then calculated for each description category.

**Analytical purpose:**

Explore whether app description length is associated with differences in average user ratings.

### Step 5: Identifying the Highest-Rated App in Each Genre

A SQL window function is used to rank applications within their respective genres.

```sql
SELECT prime_genre, track_name, user_rating
FROM (
    SELECT
        prime_genre,
        track_name,
        user_rating,
        RANK() OVER (
            PARTITION BY prime_genre
            ORDER BY user_rating DESC, rating_count_tot DESC
        ) AS rank
    FROM AppleStore
) AS a
WHERE a.rank = 1;
```

**Explanation:**

- `PARTITION BY prime_genre` divides the dataset into separate genre groups.
- `ORDER BY user_rating DESC` ranks applications by their user ratings.
- `rating_count_tot DESC` uses the total number of ratings as a secondary ranking criterion.
- `RANK()` assigns a ranking within each genre.
- The outer query selects applications ranked first in their respective genres.

This approach identifies the highest-ranked applications in each category while accounting for ties.

## 4. Key Results and Findings

The following table provides a structured place to record the results obtained after executing the SQL queries.

| Analysis | Result |
|---|---|
| Unique apps in `AppleStore` | _Add result_ |
| Unique apps in combined descriptions | _Add result_ |
| Missing values identified | _Add result_ |
| Genre with the highest number of apps | _Add result_ |
| Minimum user rating | _Add result_ |
| Maximum user rating | _Add result_ |
| Overall average user rating | _Add result_ |
| Average rating: Paid vs. Free | _Add results_ |
| Average rating by language category | _Add results_ |
| Ten lowest-rated genres | _Add results_ |
| Average rating by description length | _Add results_ |

**Visual Documentation**

Screenshots of SQL query outputs can be stored in the `visuals/` directory and embedded in this section.

Example:

```markdown
![Paid vs. Free App Ratings](../visuals/paid_vs_free.png)
```

Recommended visual outputs include:

- App distribution by genre.
- Average ratings for paid and free applications.
- Average ratings by supported-language category.
- Lowest-rated app genres.
- Average ratings by description-length category.
- Highest-rated applications in each genre.

*Note: Actual numerical findings and visual outputs should be added after executing the queries against the dataset.*

## 5. Technical Notes and Limitations

1. **Query execution:** The SQL statements in the original script are not terminated with semicolons. When executing the entire file, add the required statement terminators or execute the queries individually, depending on the SQL environment.

2. **Execution order:** The description consolidation query must be executed first because subsequent validation and description-length analysis depend on the `apple_store_description_combined` table.

3. **Language-category label:** The final category in the language-based `CASE` expression is labelled `'<30 languages'`, although it represents applications supporting more than 30 languages. This should be corrected to `'>30 languages'`. The existing spelling of `langauges` should also be corrected to `languages`.

4. **Applications with zero ratings:** If unrated applications are represented by `user_rating = 0`, including them in average calculations may reduce the reported averages. A separate analysis excluding unrated applications would help assess the impact.

5. **Association versus correlation:** The queries compare average ratings across different groups. These comparisons can reveal associations but do not establish statistical correlation or causation.

6. **Ranking ties:** `RANK()` assigns the same rank to applications with identical ordering values. Consequently, more than one application may be returned for a genre when a tie occurs at rank 1.

7. **SQL dialect compatibility:** The queries are written for SQLite. Window functions require SQLite version 3.25.0 or later. Other database systems, including MySQL and PostgreSQL, support similar functionality, although minor syntax adjustments may be necessary.

8. **Description-table consistency:** Using `UNION ALL` retains duplicate records. Before joining the consolidated descriptions to the main app table, verify that each app ID has the expected number of description records to avoid unintended row multiplication.

## 6. Conclusion

This project demonstrates how SQL can be used to validate, organize, and analyse app store data to investigate factors associated with user ratings.

The analysis covers app distribution across genres, pricing categories, supported languages, description lengths, and the highest-rated applications within each genre.

Once the query results have been populated, the findings can support evidence-based observations about app characteristics and category-level competition. However, the results should be interpreted carefully: differences in average ratings do not independently establish causation or identify market demand.

## 7. Future Improvements

The following improvements could extend the scope and reliability of the analysis:

- **Refine rating comparisons:** Exclude unrated applications and compare the results with the original averages.
- **Explore combined factors:** Analyse interactions between pricing categories, supported-language groups, and app genres.
- **Include additional variables:** Incorporate rating counts, content ratings, app size, and other available app characteristics.
- **Improve query reusability:** Create SQL views for consolidated description data and frequently used classification logic.
- **Strengthen statistical analysis:** Use suitable statistical methods to investigate relationships between app characteristics and user ratings.
- **Develop a dashboard:** Present the key findings through an interactive dashboard using Power BI or another business intelligence platform.

---

**Project Focus:** SQL Data Analysis | Data Validation | Exploratory Data Analysis | Window Functions | App Store Analytics

**Tools:** SQL | SQLite
