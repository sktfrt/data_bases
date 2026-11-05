```sql
drop table if exists a;

create table a(
	name text,
	month int,
	salary int
);

insert into a (name, month, salary) values
	('Vasya', 1, 1000),
	('Vasya', 2, 2000),
	('Vasya', 3, 2000),
	('Vasya', 4, 2005),
	('Petya', 1, 500),
	('Ivan', 3, 200),
	('Ivan', 4, 203);


select *, sum(salary) over () from a where name = 'Vasya'; -- оконная функция
select *, sum(salary) over () from a;
select *, sum(salary) over (partition by name) from a;

select 
	*, sum(salary) over grouped 
	from a
	window grouped as (partition by name);

select *, sum(salary) over (partition by name order by month) from a where name = 'Vasya';
select *, sum(salary) over (
	partition by name 
	order by month
	rows between 2 preceding and current row
	) from a;

select *, sum(salary) over (
	partition by name 
	order by month
	rows between 1 preceding and following
	) from a;

select *, sum(salary) over (
	partition by name 
	rows between 1 preceding and following
	) from a; -- постгрес сам придумает порядок, ub

select 
	*, 
	row_number over (
		partition by name 
		order by month
		rows between 1 preceding and following
	) from a;
	
select 
	*, 
	rank() over (
		partition by name 
		order by month
		rows between 1 preceding and following
	) from a;

select 
	*, 
	lag(name, 1) over (   -- что мы смотрим назад и на сколько далеко смотреть
		partition by name 
		order by month
		rows between 1 preceding and following
	) from a;

select 
	*, 
	lead(month) over (   -- lag opposite
		partition by name 
		order by month
		rows between 1 preceding and following
	) from a;

```
