# Welcome to the Part-3-All-About-Joins-&-Union!

## LEFT JOIN
This retrieves all rows from the left table and only matching rows from the right table. If there’s no match, NULL values are returned
```SQL
SELECT a.*, b.*
FROM tableA a
LEFT JOIN tableB b ON a.common_column = b.common_column;
```
## RIGHT JOIN 
It works just like LEFT JOIN but in reverse. It includes all records from the right table and only matching records from the left table.
```SQL
SELECT a.*, b.*
FROM tableA a
RIGHT JOIN tableB b ON a.common_column = b.common_column;
```

## INNER JOIN
This returns only the common rows that exist in both tables. As you can see in the Venn diagram, only the overlapping section is selected. Let’s check it out in SQL
```SQL
SELECT a.id, b.id
FROM tableA a
INNER JOIN tableB b ON a.id = b.id
```
## CROSS JOIN
It returns the Cartesian product of two tables, meaning every row from Table A is paired with every row from Table B
```SQL
SELECT a.*, b.*
FROM tableA a
CROSS JOIN tableB b
```
## NATURAL JOIN
It automatically combines tables based on columns with same name and compatible data types in both tables.
```SQL
SELECT a.*, b.*
FROM tableA a
NATURAL JOIN tableB b
```

## UNION
* Combines result sets and removes duplicate rows.
* Uses an implicit DISTINCT, which can slow down performance on large datasets.
* Orders results arbitrarily unless ORDER BY is specified.
```SQL
SELECT ID
FROM TABLE_A A
UNION
SELECT ID
FROM TABLE_B B
```

## UNION ALL
* Combines result sets **without removing duplicates**.
* Faster than UNION since no deduplication is performed.
* Preserves all occurrences of values.

```SQL
SELECT ID
FROM TABLE_A A
UNION ALL
SELECT ID
FROM TABLE_B B
```