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