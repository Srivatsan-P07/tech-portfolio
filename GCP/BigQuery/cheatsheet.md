# BigQuery Advanced SQL Cheat Sheet

A crisp reference for intermediate-to-advanced BigQuery functions, window operations, and nested data handling.

---

## 1. Conditional & Null Logic
*Handle branching logic and missing values cleanly.*

* **`CASE WHEN`**: Multi-condition branching.
  ```sql
  CASE WHEN score >= 90 THEN 'A' WHEN score >= 80 THEN 'B' ELSE 'C' END
  ```
* **`IF`**: Shorthand single-condition check.
  ```sql
  IF(status = 'active', 1, 0)
  ```
* **`COALESCE`**: Returns the first non-null value in a list.
  ```sql
  COALESCE(phone_mobile, phone_home, 'N/A')
  ```
* **`NULLIF`**: Returns `NULL` if two expressions are equal (great for avoiding division by zero).
  ```sql
  revenue / NULLIF(clicks, 0)
  ```
* **`IFNULL`**: Replaces `NULL` with a specified fallback value.
  ```sql
  IFNULL(discount, 0)
  ```

---

## 2. Advanced Aggregations
*Summarize data with built-in filters and array/string builders.*

* **`COUNTIF`**: Counts rows that meet a condition without needing a `CASE` statement.
  ```sql
  COUNTIF(order_status = 'completed')
  ```
* **`SUM` / `AVG` / `MIN` / `MAX`**: Standard aggregations (can be paired with `DISTINCT`).
  ```sql
  SUM(DISTINCT user_id)
  ```
* **`STRING_AGG`**: Concatenates values into a single string with a delimiter.
  ```sql
  STRING_AGG(DISTINCT tag, ', ' ORDER BY tag)
  ```
* **`ARRAY_AGG`**: Collects values into an array (use `IGNORE NULLS` to skip nulls).
  ```sql
  ARRAY_AGG(page_url IGNORE NULLS ORDER BY event_time LIMIT 5)
  ```
* **`APPROX_COUNT_DISTINCT`**: Fast, memory-efficient approximate unique count (HyperLogLog++).
  ```sql
  APPROX_COUNT_DISTINCT(session_id)
  ```

---

## 3. Window Functions (`OVER`)
*Perform calculations across a set of table rows related to the current row.*

* **`OVER (PARTITION BY ... ORDER BY ...)`**: Defines the grouping and sorting for the window.
  ```sql
  SUM(sales) OVER (PARTITION BY region ORDER BY sale_date)
  ```
* **`ROW_NUMBER()`**: Assigns a unique sequential integer (`1, 2, 3, 4`).
  ```sql
  ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at DESC)
  ```
* **`RANK()` & `DENSE_RANK()`**: Ranking with gaps (`1, 2, 2, 4`) vs. without gaps (`1, 2, 2, 3`).
  ```sql
  DENSE_RANK() OVER (ORDER BY total_points DESC)
  ```
* **`LAG()` & `LEAD()`**: Accesses data from a previous or subsequent row without a self-join.
  ```sql
  LAG(price, 1) OVER (PARTITION BY ticker ORDER BY trade_date)
  ```
* **`FIRST_VALUE()` & `LAST_VALUE()`**: Fetches the first or last value in the window frame.
  ```sql
  FIRST_VALUE(url) OVER (PARTITION BY session_id ORDER BY timestamp)
  ```

---

## 4. Rolling Windows (Frame Clauses)
*Restrict window functions to a sliding range of rows or time intervals.*

* **`ROWS BETWEEN`**: Physical row-based sliding window (e.g., 7-row moving average).
  ```sql
  AVG(rev) OVER (ORDER BY dt ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)
  ```
* **`RANGE BETWEEN`**: Value-based sliding window (e.g., 7-day rolling sum using `UNIX_DATE`).
  ```sql
  SUM(rev) OVER (ORDER BY UNIX_DATE(dt) RANGE BETWEEN 6 PRECEDING AND CURRENT ROW)
  ```
* **`UNBOUNDED PRECEDING / FOLLOWING`**: Anchors the window to the very start or end of the partition.
  ```sql
  SUM(rev) OVER (ORDER BY dt ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) -- Running total
  ```

---

## 5. Arrays & Nested Data (`STRUCT` / `ARRAY`)
*Work natively with BigQuery's repeated and nested fields.*

* **`UNNEST`**: Flattens an `ARRAY` into a table of rows.
  ```sql
  SELECT user_id, item FROM orders, UNNEST(items_array) AS item
  ```
* **`STRUCT`**: Groups multiple fields into a single nested object.
  ```sql
  STRUCT(city, state, zip) AS address_info
  ```
* **`OFFSET` & `ORDINAL`**: Accesses array elements safely (`0-based` vs `1-based`; `SAFE_` prevents out-of-bounds errors).
  ```sql
  tags[SAFE_OFFSET(0)] -- First element, returns NULL if empty
  ```
* **`ARRAY_LENGTH`**: Returns the number of elements in an array.
  ```sql
  WHERE ARRAY_LENGTH(tags) > 0
  ```

---

## 6. Post-Window Filtering & Shaping
*Filter and reshape results cleanly without extra CTEs.*

* **`QUALIFY`**: Filters the results of window functions (like `HAVING` is to `GROUP BY`).
  ```sql
  SELECT * FROM events QUALIFY ROW_NUMBER() OVER (PARTITION BY id ORDER BY ts DESC) = 1
  ```
* **`EXCEPT` & `REPLACE`**: Select all columns while dropping or modifying specific ones.
  ```sql
  SELECT * EXCEPT(ssn, password), UPPER(country) AS country FROM users
  ```
* **`PIVOT` & `UNPIVOT`**: Rotates rows into columns (and vice versa).
  ```sql
  SELECT * FROM sales PIVOT(SUM(amount) FOR quarter IN ('Q1', 'Q2', 'Q3', 'Q4'))
  ```

---

## 7. String Functions
*Build, inspect, normalize, and extract text values.*

* **`CONCAT`**: Joins strings together (returns `NULL` if any input is `NULL`).
  ```sql
  CONCAT(first_name, ' ', last_name)
  ```
* **`LOWER` / `UPPER`**: Changes text to lowercase or uppercase.
  ```sql
  LOWER(email)
  ```
* **`TRIM` / `LTRIM` / `RTRIM`**: Removes whitespace or specified characters from string edges.
  ```sql
  TRIM(raw_value)
  ```
* **`LENGTH`**: Returns the length of a string in characters (or bytes for `BYTES`).
  ```sql
  LENGTH(product_name)
  ```
* **`SUBSTR`**: Extracts a substring by position and optional length.
  ```sql
  SUBSTR(order_code, 1, 3)
  ```
* **`SPLIT`**: Splits a string into an array using a delimiter.
  ```sql
  SPLIT(csv_tags, ',')
  ```
* **`STARTS_WITH` / `ENDS_WITH`**: Checks whether a string begins or ends with a prefix or suffix.
  ```sql
  STARTS_WITH(page_path, '/products')
  ```
* **`REGEXP_CONTAINS` / `REGEXP_EXTRACT` / `REGEXP_REPLACE`**: Tests, extracts, or replaces text using RE2 regular expressions.
  ```sql
  REGEXP_EXTRACT(email, r'^[^@]+@([^@]+)$')
  ```
* **`FORMAT`**: Produces a formatted string using printf-style format specifiers.
  ```sql
  FORMAT('Order %d: %s', order_id, status)
  ```

---

## 8. Date, Time & Safe Casting
*Essential utilities for time-series and dirty data.*

* **`DATE_TRUNC` / `TIMESTAMP_TRUNC`**: Truncates a date/timestamp to a specific granularity (`DAY`, `WEEK`, `MONTH`).
  ```sql
  DATE_TRUNC(order_date, MONTH)
  ```
* **`DATE_DIFF` & `DATE_ADD`**: Calculates intervals or shifts dates.
  ```sql
  DATE_DIFF(CURRENT_DATE(), signup_date, DAY)
  ```
* **`SAFE_CAST`**: Converts data types, returning `NULL` instead of throwing an error on bad data.
  ```sql
  SAFE_CAST(raw_age AS INT64)
  ```
* **`PARSE_DATE` / `FORMAT_DATE`**: Converts between strings and dates using format elements (`%Y`, `%m`, `%d`).
  ```sql
  PARSE_DATE('%Y%m%d', '20261127')
  ```