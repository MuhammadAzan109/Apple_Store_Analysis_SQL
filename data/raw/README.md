# Data

The data files are **not included** in this repository. Download the dataset from its original source and place the CSV files in `data/raw/`:

- Source: Data is taken from kaggle
- Files expected: one app-details file (imported as `AppleStore`) and four description files (imported as `appleStore_description1` to `appleStore_description4`)

## Importing into SQLite (DB Browser for SQLite)

1. *File → Import → Table from CSV file…*
2. Choose a CSV and set the table name exactly as shown above (the SQL script uses these names).
3. Tick *Column names in first line* and import. Repeat for all five files.
4. Column names must match those the queries use (for example `lang_num` with an underscore; rename if your import produced a different name).

## Tables and columns used by the queries

**`AppleStore`**

| Column | Used for |
|---|---|
| `id` | Unique app id; join key |
| `track_name` | App name |
| `price` | Free vs paid |
| `user_rating` | Average user rating (target of most queries) |
| `prime_genre` | App genre |
| `lang_num` | Number of supported languages |
| `rating_count_tot` | Tie-breaker for the top app per genre |

**`appleStore_description1` … `appleStore_description4`** (combined into `apple_store_description_combined`)

| Column | Used for |
|---|---|
| `id` | Join key to `AppleStore` |
| `app_desc` | Description text (its length is analysed) |
