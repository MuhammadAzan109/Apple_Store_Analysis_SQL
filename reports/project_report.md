# Apple App Store Data Analysis Using SQL

## Project Overview

This project applies SQL-based data analysis techniques to an Apple App Store dataset to examine application characteristics and their relationship with user ratings.

The analysis focuses on application genres, pricing models, supported languages, description length, and rating distributions. It also identifies the highest-rated applications within individual genres.

The project demonstrates the use of SQL for data validation, data consolidation, exploratory analysis, aggregation, and ranking. Its objective is to explore patterns in app store data and understand how different application characteristics are associated with user ratings.

## Project Objectives

- Validate the consistency and completeness of the Apple App Store dataset.
- Consolidate application descriptions stored across multiple tables.
- Examine application distribution across different genres.
- Analyse overall user-rating patterns.
- Compare ratings between free and paid applications.
- Investigate the relationship between supported languages and average ratings.
- Identify genres with comparatively lower average ratings.
- Examine the association between application description length and user ratings.
- Identify the highest-rated application within each genre.

## Dataset Description

The project uses the following database tables:

| Table | Description |
|---|---|
| `AppleStore` | Contains application-level information, including app ID, name, price, user rating, genre, supported languages, and total rating counts. |
| `appleStore_description1` | Contains a portion of application descriptions. |
| `appleStore_description2` | Contains a portion of application descriptions. |
| `appleStore_description3` | Contains a portion of application descriptions. |
| `appleStore_description4` | Contains a portion of application descriptions. |
| `apple_store_description_combined` | Consolidated description table created by combining the four description tables. |

### Key Columns

**AppleStore**

- `id` – Application identifier.
- `track_name` – Application name.
- `price` – Application price.
- `user_rating` – User rating.
- `prime_genre` – Application category.
- `lang_num` – Number of supported languages.
- `rating_count_tot` – Total number of ratings.

**Description Tables**

- `id` – Application identifier.
- `app_desc` – Application description.

## Repository Structure

```text
Apple-Store-SQL-Analysis/
│
├── README.md
│
├── sql/
│   └── applestoreAnalysis.sql
│
└── data/
    └── README.md
```

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| SQL | Data querying and analysis |
| SQLite | Database environment |
| SQL Window Functions | Ranking applications within genres |
| Aggregate Functions | Calculating counts, minimum, maximum, and average ratings |
| CASE Expressions | Classifying applications into analytical categories |
| UNION ALL | Consolidating application description tables |
| JOIN | Combining application information with descriptions |

## SQL Analysis and Methodology

### 1. Description Table Consolidation

The four application description tables are combined into a single table using `UNION ALL`.

```sql
CREATE TABLE apple_store_description_combined AS
SELECT * FROM appleStore_description1
UNION ALL SELECT * FROM appleStore_description2
UNION ALL SELECT * FROM appleStore_description3
UNION ALL SELECT * FROM appleStore_description4;
```

This operation consolidates application descriptions into a single table, making them available for subsequent validation and analysis.

### 2. Data Validation

Data validation queries are used to examine the completeness and consistency of the database.

The validation process includes:

- Comparing the number of distinct application IDs in the main and consolidated description tables.
- Identifying missing application names.
- Checking for missing user ratings.
- Identifying missing application genres.
- Checking for missing application descriptions.

These checks provide an initial assessment of data quality before performing analytical operations.

### 3. Exploratory Data Analysis

Exploratory analysis examines the distribution of applications and their rating characteristics.

The analysis includes:

**Application Distribution by Genre**

Counts applications within each genre and sorts the categories according to their application counts.

**Overall Rating Analysis**

Calculates the minimum, maximum, and average user ratings to examine the overall rating distribution.

### 4. Application Rating Analysis

This stage investigates how selected application characteristics relate to user ratings.

**Paid vs. Free Applications**

Uses conditional SQL logic to classify applications according to their price and compare average user ratings between paid and free applications.

**Supported Languages**

Groups applications into three categories based on the number of supported languages:

- Fewer than 10 languages.
- Between 10 and 30 languages.
- More than 30 languages.

Average ratings are compared across these categories.

**Lowest-Rated Genres**

Calculates average user ratings by genre and identifies the ten genres with the lowest average ratings.

**Description Length Analysis**

Combines application information with the consolidated description table using application IDs. Application descriptions are classified according to character length:

- Short: Fewer than 500 characters.
- Medium: 500–1,000 characters.
- Long: More than 1,000 characters.

Average user ratings are then compared across these description categories.

### 5. Ranking Applications by Genre

SQL window functions are used to identify the highest-rated applications within each genre.

The ranking process uses:

- `PARTITION BY` to divide applications into genre-specific groups.
- `ORDER BY` to rank applications by user rating in descending order.
- `rating_count_tot` as a secondary ranking criterion.
- `RANK()` to assign rankings within each genre.

This analysis identifies the highest-ranked applications in each category while accounting for tied rankings.

## SQL Concepts Demonstrated

The project demonstrates practical applications of the following SQL concepts:

- Data validation and quality checks.
- `SELECT`, `WHERE`, and `ORDER BY`.
- `GROUP BY` and aggregate functions.
- `COUNT()`, `MIN()`, `MAX()`, and `AVG()`.
- Conditional expressions using `CASE`.
- Table consolidation using `UNION ALL`.
- Relational data operations using `JOIN`.
- Subqueries.
- Window functions using `RANK()`.
- Data classification and categorical analysis.

## Execution Instructions

### Prerequisites

- SQLite database environment.
- Apple App Store dataset.
- Application description tables.
- SQL script included in the `sql/` directory.

### Running the Analysis

1. Set up the SQLite database.
2. Import the main `AppleStore` table.
3. Import the four application description tables.
4. Open `sql/applestoreAnalysis.sql` in your SQL environment.
5. Execute the description consolidation statement first.
6. Run the data validation queries.
7. Execute the exploratory and application-rating analysis queries.

The consolidated description table must exist before executing the queries that depend on application descriptions.

## Technical Considerations and Limitations

- **Description table consistency:** `UNION ALL` retains duplicate records. Application IDs should be checked to ensure that joining the consolidated table does not unintentionally multiply application records.
- **Missing values:** Missing values in important fields can affect the interpretation of analytical results.
- **Zero-rated applications:** Applications represented by a rating of zero may influence average-rating calculations. Their treatment should be considered when interpreting comparisons.
- **Association and causation:** Comparisons of average ratings identify differences between groups but do not establish causal relationships.
- **Ranking ties:** `RANK()` can return multiple applications with the same first-place ranking within a genre.
- **SQL dialect:** The queries are written for SQLite. Window functions require SQLite version 3.25.0 or later. Minor syntax adjustments may be required when using other database systems.
- **Query execution:** SQL statements should be properly terminated with semicolons when executing the complete script.
- **Category classification:** The supported-language classification labels should accurately reflect their corresponding conditions.

## Future Improvements

- Perform additional data-quality checks before analysis.
- Evaluate the effect of excluding applications with zero ratings.
- Examine combinations of application characteristics, including genre, pricing, and language support.
- Incorporate additional application attributes where available.
- Apply statistical techniques to investigate relationships between application characteristics and ratings.
- Improve query reusability through SQL views.
- Develop an interactive dashboard to communicate analytical findings.

## Project Scope

This project focuses on SQL-based data validation, exploratory data analysis, and application-rating comparisons using Apple App Store data. The analysis is intended for educational and portfolio purposes and demonstrates practical database querying and analytical techniques.

---

**Technologies:** SQL | SQLite

**Project Area:** Data Analytics | Exploratory Data Analysis | Database Management | App Store Analytics
