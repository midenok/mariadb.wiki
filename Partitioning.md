### Useful traces
https://github.com/tempesta-tech/mariadb/issues/481
```c++
#0  get_part_id_hash (num_parts=3, part_expr=0x7fff7c077370, part_id=0x7fffe52aa8b8, func_value=0x7fffe52aa848) at /home/midenok/src/mariadb/trunk/src/sql/sql_partition.cc:2901
#1  0x0000000000d26012 in get_partition_id_hash_sub (part_info=0x7fff7c0769b0, part_id=0x7fffe52aa8b8) at /home/midenok/src/mariadb/trunk/src/sql/sql_partition.cc:3810
#2  0x0000000000d25984 in get_partition_id_with_sub (part_info=0x7fff7c0769b0, part_id=0x7fffe52aaa28, func_value=0x7fffe52aa948) at /home/midenok/src/mariadb/trunk/src/sql/sql_partition.cc:3772
#3  0x0000000000d13e73 in get_part_for_buf (buf=0x7fff7c072bd8 "\371!", rec0=0x7fff7c072bc0 "\371!", part_info=0x7fff7c0769b0, part_id=0x7fffe52aaa28) at /home/midenok/src/mariadb/trunk/src/sql/sql_partition.cc:273
#4  0x00000000013f96d0 in ha_partition::update_row (this=0x7fff7c0721b8, old_data=0x7fff7c072bd8 "\371!", new_data=0x7fff7c072bc0 "\371!") at /home/midenok/src/mariadb/trunk/src/sql/ha_partition.cc:4343
#5  0x0000000000b12861 in handler::ha_update_row (this=0x7fff7c0721b8, old_data=0x7fff7c072bd8 "\371!", new_data=0x7fff7c072bc0 "\371!") at /home/midenok/src/mariadb/trunk/src/sql/handler.cc:6245
#6  0x00000000008d711a in mysql_update (thd=0x7fff7c000d50, table_list=0x7fff7c013a48, fields=..., values=..., conds=0x0, order_num=0, order=0x0, limit=18446744073709551615, handle_duplicates=DUP_ERROR, ignore=false, found_return=0x7fffe52acfd8, updated_return=0x7fffe52acfd0) at /home/midenok/src/mariadb/trunk/src/sql/sql_update.cc:942
#7  0x00000000007b0897 in mysql_execute_command (thd=0x7fff7c000d50) at /home/midenok/src/mariadb/trunk/src/sql/sql_parse.cc:4565
#8  0x00000000007a8a03 in mysql_parse (thd=0x7fff7c000d50, rawbuf=0x7fff7c013978 "update t set v= 1", length=17, parser_state=0x7fffe52ae640, is_com_multi=false, is_next_command=false) at /home/midenok/src/mariadb/trunk/src/sql/sql_parse.cc:8009
```