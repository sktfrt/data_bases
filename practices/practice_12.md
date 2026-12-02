```sql
drop table if exists edge;

create table edge (
	a int,
	b int
);

insert into edge values
	(1, 2),
	(2, 10),
	(1, 11);

with recursive cte as (
	select b node, 1 as step from edge where a = 1
	union all
	select edge.b, step + 1 from edge, cte where cte.node = edge.a
)
search depth first by node set ord -- bfs, breadth = dfs
select * from cte order by ord asc
```