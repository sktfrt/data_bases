```sql
drop table if exists bar;
drop table if exists library;
drop function if exists LibraryRequestChecker();

create table bar(name text);

insert into bar values ('vasya'), ('Pavel'), ('Pasha'), ('petya');
create function LibraryRequestChecker()
returns trigger -- предобработка
language plpgsql
as $$
begin
	new.name := 'Ivan Ivanovich';
	new.email := lower(new.email); -- как то так но не так
	--old;
	return new; 
end
select * from bar;



create table library(
	name text not null,
	age int check (age > 12),
	email text not null -- check (email = lower(email))
);

insert into library values ('Pasha', 15, 'pasha@mail.ru'), ('Pavel', 16, 'Pasha@mail.ru');

select * from library; -- хотим разные email(

create function LibraryRequestChecker()
returns trigger -- предобработка
language plpgsql
as $$
begin
	new.name := 'Ivan Ivanovich';
	new.email := lower(new.email); -- как то так но не так
	--old;
	return new; 
end
$$;

-- old = row_past
-- new = row_future

drop trigger if exists b_trigger on library;

create trigger b_trigger
before insert  -- /after, insert ot update, instead of insert
on library
for each row -- for each, for each statement(default)
execute function LibraryRequestChecker();

-- select LibraryRequestChecker() --- error

insert into library values ('Aboba', 99, 'aboba@mail.ru'), ('abaoba', 1000, 'aaa');

select * from library;
```

```sql
create function Fix()
returns trigger
language plpgsql
as $$
begin 
    if (select count(*) from (select 1 from map where x = new.x and y = new.y and object = 'wall')) > 0
        then return null;
    end if;
    return new;
end
$$;

create trigger b_trigger
before update
on map
for each row
execute function Fix();
```