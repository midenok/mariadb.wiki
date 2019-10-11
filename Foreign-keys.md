### Update cascade
```sql
# This command makes this script idempotent
drop table if exists c1;
# "Parent" or "referenced" table
create or replace table p1(id int primary key);
insert into p1 values (1), (2);
# "Child" or "referencing" table
create or replace table c1(id int, foreign key (id) references p1(id) on update cascade);
# Inserting of keys that do not exist on the parent side is prohibited
insert into c1 values (3);
# But OK otherwise
insert into c1 values (1);
# Similarly we can't UPDATE to non-existing parent key
update c1 set id= 3;
# But we can if parent key exists
update c1 set id= 2;
# OTOH if we UPDATE parent key the child is updated too
update p1 set id= id + 2;
# What is c1.id value do you think? It's 4 because it was 2 and we added 2. Now we know how it works.
select * from c1;
# But what could have been if there is no ON UPDATE CASCADE and we update parent?
create or replace table c1(id int, foreign key (id) references p1(id));
insert into c1 values (4);
# Well, it's restricted because ON UPDATE RESTRICT clause is applied by default
update p1 set id= id + 10;
# So, if we really want to break consistency we can use ON UPDATE NO ACTION
create or replace table c1(id int, foreign key (id) references p1(id) on update no action);
insert into c1 values (4);
# Now this is not prohibited
update p1 set id= id + 10;
# And finally we see that c1 points to non-existent record
select * from p1;
select * from c1;
```