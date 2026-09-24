# PRACTICE 4

селекты, avg от аргкментов с нуллами их не учитывает никак  
group by  

```sql
select weight, sum(1) from cat
	group by weight;

select count(name) from cat;
-- count игнорирует нуллы, но count(*) считает все

select weight, count(*) from cat
	group by weight;

select * from cat 
	order by weight asc;

-- asc == default
-- asc по возвр, desc по убывнию, нуллы будут выше любого значения

select * from cat 
	order by weight desc nulls last
	limit 3;

select name, avg(weight) from cat
	group by name
	where avg(weight > 0.002) -- ошибка! where работает на отедльные кортежи,

select name, avg(weight) from cat
	group by name
	having avg(weight > 0.002) -- работает с результатами функций

select * from (
select name, avg(weight) from cat
	group by name
) where weight > 0.002

select (select weight from cat where name = 'Vasya'), * from (
select name, avg(weight) from cat
	group by name
) where weight > 0.002
```