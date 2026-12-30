# Summarise a table with SQL

The examples use one table:

```sql
CREATE TABLE orders (customer TEXT, amount INTEGER);
INSERT INTO orders VALUES ('Asha', 120), ('Asha', 80), ('Ravi', 50), ('Meena', NULL);
```

## Count, total and average

```sql
SELECT COUNT(*), COUNT(amount), SUM(amount) FROM orders;   -- 4, 3, 250
SELECT ROUND(AVG(amount), 2) FROM orders;                  -- 83.33
```

`COUNT(*)` counts rows. `COUNT(amount)`, `SUM` and `AVG` skip `NULL`.

## One result per group

```sql
SELECT customer, SUM(amount) AS total
FROM orders
GROUP BY customer
ORDER BY total DESC;        -- Asha 200, Ravi 50, Meena NULL
```

`NULL` sorts last here in SQLite and MySQL. PostgreSQL puts it first unless you add `NULLS LAST`.

## Filter rows or groups

```sql
SELECT customer, SUM(amount)
FROM orders
WHERE amount > 60           -- filters rows before grouping
GROUP BY customer
HAVING SUM(amount) > 100;   -- filters groups after grouping: Asha 200
```

## Missing values

```sql
SELECT COUNT(*) FROM orders WHERE amount IS NULL;   -- 1
SELECT COUNT(*) FROM orders WHERE amount = NULL;    -- 0, never matches
SELECT SUM(COALESCE(amount, 0)) FROM orders WHERE customer = 'Meena';   -- 0
```
