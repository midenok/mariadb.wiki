### Get handler from (part_id, subpart_id)
```c++
      uint32 sf, sa; /* subpartition factor and subpartition addition */
      if (sub_elem)
      {
        DBUG_ASSERT(part_info->num_subparts);
        sf= part_info->num_subparts;
        sa= sub_elem->id;
      }
      else
      {
        DBUG_ASSERT(!part_info->num_subparts);
        sf= 1;
        sa= 0;
      }
      handler **files= ((ha_partition *)(table->file))->get_child_handlers();
      handler *file= files[part_elem->id * sf + sa];
```
### prune_partitions() functions
* find_used_partitions()
* vers_update_range_constants()
* Item_cond_and::get_mm_tree()

#### vers_update_range_constants() functions
* check_range_constants()

#### find_used_partitions() functions
* get_part_iter_for_interval_via_mapping()
* get_part_iter_for_interval_cols_via_map()
* mark_full_partition_used_no_parts()
* get_next_partition_via_walking()

#### get_part_iter_for_interval_via_mapping() functions
* get_partition_id_range_for_endpoint()

#### get_partition_id_range_for_endpoint() functions
* Item_func_unix_timestamp::val_int_endpoint()

#### get_part_iter_for_interval_cols_via_map() functions
* get_partition_id_cols_range_for_endpoint()

#### get_next_partition_via_walking() functions
* vers_get_partition_id()

#### check_range_constants() functions
* partition_info_compare_column_values()
* Field_timestampf::cmp()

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
https://github.com/tempesta-tech/mariadb/issues/97
```c++
#0  partition_info::check_range_constants (this=0x7fffb6861748, thd=0x7fffb6816070) at /home/midenok/src/mariadb/midenok/src/sql/partition_info.cc:1533
#1  0x0000000000ad0566 in fix_partition_func (thd=0x7fffb6816070, table=0x7ffff7f4f350, is_create_table_ind=0x1) at /home/midenok/src/mariadb/midenok/src/sql/sql_partition.cc:1706
#2  0x00000000007c82e1 in open_table_from_share (thd=0x7fffb6816070, share=0x7ffff7f4ed40, alias=0x121e46f "", db_stat=0x0, prgflag=0x1, ha_open_flags=0x0, outparam=0x7ffff7f4f350, is_create_table=0x1) at /home/midenok/src/mariadb/midenok/src/sql/table.cc:3262
#3  0x0000000000929de4 in ha_create_table (thd=0x7fffb6816070, path=0x7ffff7f516a0 "./test/t3", db=0x7fffb6860950 "test", table_name=0x7fffb6860308 "t3", create_info=0x7ffff7f51ca0, frm=0x7ffff7f51690) at /home/midenok/src/mariadb/midenok/src/sql/handler.cc:4693
#4  0x00000000007dfc59 in rea_create_table (thd=0x7fffb6816070, frm=0x7ffff7f51690, path=0x7ffff7f516a0 "./test/t3", db=0x7fffb6860950 "test", table_name=0x7fffb6860308 "t3", create_info=0x7ffff7f51ca0, file=0x7fffb68649b8, no_ha_create_table=0x0) at /home/midenok/src/mariadb/midenok/src/sql/unireg.cc:484
#5  0x000000000078dbe1 in create_table_impl (thd=0x7fffb6816070, orig_db=0x7fffb6860950 "test", orig_table_name=0x7fffb6860308 "t3", db=0x7fffb6860950 "test", table_name=0x7fffb6860308 "t3", path=0x7ffff7f516a0 "./test/t3", options=..., create_info=0x7ffff7f51ca0, alter_info=0x7ffff7f51bf0, create_table_mode=0x0, is_trans=0x7ffff7f518fe, key_info=0x7ffff7f51680, key_count=0x7ffff7f51674, frm=0x7ffff7f51690) at /home/midenok/src/mariadb/midenok/src/sql/sql_table.cc:4974
#6  0x000000000078e220 in mysql_create_table_no_lock (thd=0x7fffb6816070, db=0x7fffb6860950 "test", table_name=0x7fffb6860308 "t3", create_info=0x7ffff7f51ca0, alter_info=0x7ffff7f51bf0, is_trans=0x7ffff7f518fe, create_table_mode=0x0) at /home/midenok/src/mariadb/midenok/src/sql/sql_table.cc:5086
#7  0x000000000078e4d9 in mysql_create_table (thd=0x7fffb6816070, create_table=0x7fffb6860340, create_info=0x7ffff7f51ca0, alter_info=0x7ffff7f51bf0) at /home/midenok/src/mariadb/midenok/src/sql/sql_table.cc:5148
#8  0x00000000006c658f in mysql_execute_command (thd=0x7fffb6816070) at /home/midenok/src/mariadb/midenok/src/sql/sql_parse.cc:3881
#9  0x00000000006d0aa8 in mysql_parse (thd=0x7fffb6816070, rawbuf=0x7fffb6860088 "create or replace table t3 (x int) with system versioning engine myisam partition by range (x) (     partition p0 values less than (3),     partition p1 values less than (6),     partition p2 values less than (9),     partition p3 values less than (maxvalue))", length=0x103, parser_state=0x7ffff7f52690, is_com_multi=0x0, is_next_command=0x0) at /home/midenok/src/mariadb/midenok/src/sql/sql_parse.cc:7799
```
### Links
* [Issues on check_range_constants()](https://github.com/tempesta-tech/mariadb/issues?q=is%3Aissue+check_range_constants+is%3Aclosed)
* [Issues on prune_partitions()](https://github.com/tempesta-tech/mariadb/issues?q=is%3Aissue+prune_partitions+is%3Aclosed)
