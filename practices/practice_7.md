```sql
drop table if exists A;

create table A (
	val integer[],
	val2 integer[][],
	val3 integer array[3]
);

insert into A values ('{{1, 2}, {1, 2}}', '{1, 2, 3}');

create table b (
	val integer[]
);

insert into B values (array[1, 2]);

select val2[2] from a;
select val2[2.4:2.7] from a;
select val2[4:5] from a;
select val[1][1:2] from a;
select val[2:3][1] from a; -- второе число это длина пипец, или что это ебен бобен

update B set val[1][1] = 10 where true; --ok
update B set val[5] = 10 where true;
update B set val[-5] = 10 where true;
select val[-5] from B;

select unnest(val) from B; -- транспонирование

select array_agg(age) from apl_players;
select string_to_array('3,2', ',');

with cte as (
    select unnest(fouls) + 2 val from A
);

select exp(sum(ln(val))) from cte;
```
