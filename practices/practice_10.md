```sql
create function burgerSize(length int, width int, height)
returns int
window -- for C only
volatile
immutable
stable
not leakless
language plpgsql -- C
as $$ -- as $body$
declare
	a int;
begin
	a := 3;
	select length * wight * height;
	return query (select 3 union select 5);
	return query (select 7);
	return; -- return 3; - error
	if 3 > 5 then
		return 2
	else -- не работает
		return 3;
	elsif
	end if;
	return query (select 9);
end
begin
	for r in 0..2 loop
		return query select 3;
	end loop;
$$;

-- если меняем функцию то она не удаляется сама, на каждую свой экземпляр и ее можно вызвать даже если она не написана

select $$
5
$$;

create or replace procedure Iaboba;
language sql as '1';
call Iaboba;
```