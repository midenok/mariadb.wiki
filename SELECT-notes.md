### Just stacks
```c++
#0  quick_range_seq_next (rseq=0x7fa398026910, range=0x7fa39801fe88) at ../src/sql/opt_range_mrr.cc:397
#1  0x00000000009d0374 in handler::multi_range_read_next (this=0x7fa39801fd90, range_info=0x7fa3a9835088) at ../src/sql/multi_range_read.cc:296
#2  0x00000000009d0639 in Mrr_simple_index_reader::get_next (this=0x7fa398020350, range_info=0x7fa3a9835088) at ../src/sql/multi_range_read.cc:336
#3  0x00000000009d39dd in DsMrr_impl::dsmrr_next (this=0x7fa398020210, range_info=0x7fa3a9835088) at ../src/sql/multi_range_read.cc:1406
#4  0x000000000140bd9f in ha_myisam::multi_range_read_next (this=0x7fa39801fd90, range_info=0x7fa3a9835088) at ../src/storage/myisam/ha_myisam.cc:2497
#5  0x0000000000d189b0 in QUICK_RANGE_SELECT::get_next (this=0x7fa398026880) at ../src/sql/opt_range.cc:11569
#6  0x0000000000d31a61 in rr_quick (info=0x7fa3a98359f8) at ../src/sql/records.cc:369
#7  0x000000000070abdb in READ_RECORD::read_record (this=0x7fa3a98359f8) at ../src/sql/records.h:70
#8  0x00000000009020b4 in mysql_update (thd=0x7fa398000d28, table_list=0x7fa398014580, fields=..., values=..., conds=0x7fa398026370, order_num=0, order=0x0, limit=18446744073709551615, ignore=false, found_return=0x7fa3a9837370, updated_return=0x7fa3a9837368) at ../src/sql/sql_update.cc:893
#9  0x00000000007cd1da in mysql_execute_command (thd=0x7fa398000d28) at ../src/sql/sql_parse.cc:4343
#10 0x00000000007c5d66 in mysql_parse (thd=0x7fa398000d28, rawbuf=0x7fa398013f00 "update t set pk=11 where pk = 1", length=31, parser_state=0x7fa3a9838548, is_com_multi=false, is_next_command=false) at ../src/sql/sql_parse.cc:7870
```

### MIN/MAX
```
там не "строка выбирается", а значение вычисляется.. то что для min- это значение какой-то строки, это не принципиально...
17:38
enum_nested_loop_state
end_send_group(JOIN *join, JOIN_TAB *join_tab, bool end_of_records)
17:39
тут есть вызовы:
17:39
test_if_group_changed
17:39
update_sum_func
```