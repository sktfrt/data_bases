```sql

SELECT
	COUNT,
	COUNT(*)
FROM
	(
		SELECT
			COUNT(*),
			AGE
		FROM
			APL_PLAYERS
		GROUP BY
			AGE
	)
GROUP BY
	COUNT;

-- громоздко
-- CTE
WITH
	GROUPSOFAGE AS MATERIALIZED ( -- чтобы не инлайнил а создал табличку и при обращении ходил по ней, есть так же not materialized - гарантирует инлайн
		SELECT
			COUNT(*),
			AGE
		FROM
			APL_PLAYERS
		GROUP BY
			AGE
	),
	GOAWITH AS (
		SELECT
			*
		FROM
			GROUPSOFAGE
		WHERE
			COUNT > 5
	)
SELECT
	COUNT,
	COUNT(*)
FROM
	GROUPSOFAGE
GROUP BY
	COUNT;

CREATE TABLE PLAYERS (NAME TEXT PRIMARY KEY, AGE INT);

WITH
	CTE AS (
		SELECT
			A.NAME,
			A.AGE * B.AGE
		FROM
			PLAYERS A,
			PLAYERS B
	)
SELECT
	*
FROM
	CTE A,
	CTE B
WHERE -- автоматически cross join
	A.NAME = 'Grady Diangana'
	AND B.NAME = 'Grady Diangana';

-- если не инлайнить, то мы создаем табличку на 300к строк и ищем в ней что то, есл инлайнить то меньше сек
-- есть наследование табличек, ужас
WITH RECURSIVE CTE AS ( -- while
		SELECT
			1 STEP,
			1 VALUE
		UNION ALL
		SELECT
			STEP + 1,
			VALUE * (STEP + 1)
		FROM
			CTE
	)
SELECT
	*
FROM
	CTE
LIMIT
	10 -- работает, немного ленивый
	-- на самом деле recursive итеративный
```