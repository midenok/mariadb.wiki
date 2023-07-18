```
-- let $MYSQLD_DATADIR= `SELECT @@datadir`
-- exec $MYSQL_BINLOG $MYSQLD_DATADIR/master-bin.000001
```
### Replication tickets

MDEV-16370

### Log_event flags
```c++
#define LOG_EVENT_BINLOG_IN_USE_F       0x1
#define LOG_EVENT_THREAD_SPECIFIC_F 0x4
#define LOG_EVENT_SUPPRESS_USE_F    0x8
...
```
### Functions
* Log_event::write_header()
* Rows_log_event::find_row()

### Notes
Flush pending event
```
THD::binlog_flush_pending_rows_event
(void) thd->binlog_flush_pending_rows_event(TRUE, TRUE)
```
On rollback pending rows events removed.
thd->binlog_remove_pending_rows_event(TRUE, is_transactional);
```c++
#0  MYSQL_BIN_LOG::remove_pending_rows_event (this=0x22839c0 <mysql_bin_log>, thd=0x7f365c000d48, is_transactional=true) at ../src/sql/log.cc:6133
#1  0x00000000008d8c82 in THD::binlog_remove_pending_rows_event (this=0x7f365c000d48, reset_stmt=true, is_transactional=true) at ../src/sql/sql_class.cc:7191
#2  0x0000000000f3444f in binlog_truncate_trx_cache (thd=0x7f365c000d48, cache_mngr=0x7f365c0705e8, all=false) at ../src/sql/log.cc:1960
#3  0x0000000000f13ef0 in binlog_rollback (hton=0x4ad6498, thd=0x7f365c000d48, all=false) at ../src/sql/log.cc:2286
#4  0x0000000000d7fa86 in ha_rollback_trans (thd=0x7f365c000d48, all=false) at ../src/sql/handler.cc:2164
#5  0x0000000000b86168 in trans_rollback_stmt (thd=0x7f365c000d48) at ../src/sql/transaction.cc:535
#6  0x000000000096d45c in mysql_execute_command (thd=0x7f365c000d48, is_called_from_prepared_stmt=false) at ../src/sql/sql_parse.cc:6042
#7  0x000000000095db83 in mysql_parse (thd=0x7f365c000d48, rawbuf=0x7f365c016400 "create or replace table t1 (b int primary key) select a as b from t2", length=68, parser_state=0x7f366e1e3338) at ../src/sql/sql_parse.cc:8028
```

### Write statement event
```c++
#0  Log_event_writer::write_data (this=0x7fb0a86f1800, pos=0x7fb0b0013340 "create table andre_main (\nid int(11) not null auto_increment,\nprocessdate datetime default null,\nprimary key (id)\n) engine=innodb with system versioning", len=152) at ../src/sql/log_event.cc:1697
#1  0x0000557fead08be9 in Log_event::write_data (this=0x7fb0a86f1f90, buf=0x7fb0b0013340 "create table andre_main (\nid int(11) not null auto_increment,\nprocessdate datetime default null,\nprimary key (id)\n) engine=innodb with system versioning", data_length=152) at ../src/sql/log_event.h:1380
#2  0x0000557fead08c25 in Log_event::write_data (this=0x7fb0a86f1f90, buf=0x7fb0b0013340 "create table andre_main (\nid int(11) not null auto_increment,\nprocessdate datetime default null,\nprimary key (id)\n) engine=innodb with system versioning", data_length=152) at ../src/sql/log_event.h:1382
#3  0x0000557feace7656 in Query_log_event::write (this=0x7fb0a86f1f90) at ../src/sql/log_event.cc:4274
#4  0x0000557feacdb79a in Log_event_writer::write (this=0x7fb0a86f1800, ev=0x7fb0a86f1f90) at ../src/sql/log_event.h:5244
#5  0x0000557feacc6e7b in MYSQL_BIN_LOG::write_event (this=0x557fec0c3938 <mysql_bin_log>, ev=0x7fb0a86f1f90, cache_data=0x0, file=0x557fec0c3cd8 <mysql_bin_log+928>) at ../src/sql/log.cc:5355
#6  0x0000557feaccb1bd in MYSQL_BIN_LOG::write (this=0x557fec0c3938 <mysql_bin_log>, event_info=0x7fb0a86f1f90, with_annotate=0x0) at ../src/sql/log.cc:6531
#7  0x0000557fea7780a2 in THD::binlog_query (this=0x7fb0b0001f48, qtype=THD::STMT_QUERY_TYPE, query_arg=0x7fb0b0013340 "create table andre_main (\nid int(11) not null auto_increment,\nprocessdate datetime default null,\nprimary key (id)\n) engine=innodb with system versioning", query_len=152, is_trans=false, direct=false, suppress_use=false, errcode=0) at ../src/sql/sql_class.cc:7444
#8  0x0000557fea8e5bc1 in write_bin_log (thd=0x7fb0b0001f48, clear_error=true, query=0x7fb0b0013340 "create table andre_main (\nid int(11) not null auto_increment,\nprocessdate datetime default null,\nprimary key (id)\n) engine=innodb with system versioning", query_length=152, is_trans=false) at ../src/sql/sql_table.cc:1993
#9  0x0000557fea8ed7af in mysql_create_table (thd=0x7fb0b0001f48, create_table=0x7fb0b0013540, create_info=0x7fb0a86f25f8, alter_info=0x7fb0a86f2540) at ../src/sql/sql_table.cc:5488
```

### Write row event
```c++
#0  my_b_safe_write (info=0x7fb0b002a340, Buffer=0x7fb0b003a748 "\360\001", Count=24) at ../src/mysys/mf_iocache.c:1851
#1  0x0000557feace305d in Log_event_writer::write_internal (this=0x7fb0a86f1ea0, pos=0x7fb0b003a748 "\360\001", len=24) at ../src/sql/log_event.cc:1603
#2  0x0000557feace3304 in Log_event_writer::encrypt_and_write (this=0x7fb0a86f1ea0, pos=0x7fb0b003a748 "\360\001", len=24) at ../src/sql/log_event.cc:1649
#3  0x0000557feace375d in Log_event_writer::write_data (this=0x7fb0a86f1ea0, pos=0x7fb0b003a748 "\360\001", len=24) at ../src/sql/log_event.cc:1701
#4  0x0000557fead08be9 in Log_event::write_data (this=0x7fb0b001b848, buf=0x7fb0b003a748 "\360\001", data_length=24) at ../src/sql/log_event.h:1380
#5  0x0000557fead00011 in Rows_log_event::write_data_body (this=0x7fb0b001b848) at ../src/sql/log_event.cc:11996
#6  0x0000557fead09a1a in Log_event::write (this=0x7fb0b001b848) at ../src/sql/log_event.h:1391
#7  0x0000557feacdb79a in Log_event_writer::write (this=0x7fb0a86f1ea0, ev=0x7fb0b001b848) at ../src/sql/log_event.h:5244
#8  0x0000557feacc954b in MYSQL_BIN_LOG::flush_and_set_pending_rows_event (this=0x557fec0c3938 <mysql_bin_log>, thd=0x7fb0b0001f48, event=0x0, is_transactional=true)
    at ../src/sql/log.cc:6008
#9  0x0000557fea777311 in THD::binlog_flush_pending_rows_event (this=0x7fb0b0001f48, stmt_end=true, is_transactional=true) at ../src/sql/sql_class.cc:7075
#10 0x0000557fea777d55 in THD::binlog_query (this=0x7fb0b0001f48, qtype=THD::ROW_QUERY_TYPE, query_arg=0x7fb0b0013340 "insert into andre_main values (1, now())", query_len=40,
    is_trans=true, direct=false, suppress_use=false, errcode=0) at ../src/sql/sql_class.cc:7360
#11 0x0000557fea79802c in mysql_insert (thd=0x7fb0b0001f48, table_list=0x7fb0b0013448, fields=..., values_list=..., update_fields=..., update_values=..., duplic=DUP_ERROR, ignore=false)
    at ../src/sql/sql_insert.cc:1216
```