https://dev.mysql.com/doc/refman/5.7/en/dbug-package.html
```
--debug=d,ib_lock

mtr --mysqld=--debug=d,ib_lock
```
### ASAN suppressions
```bash
export ASAN_OPTIONS=suppressions=/tmp/supp
cat > /tmp/supp << EOF
interceptor_via_fun:regcomp
interceptor_via_fun:regexec
interceptor_via_fun:regerror
interceptor_via_fun:regfree
EOF
```

### MSAN
https://jira.mariadb.org/browse/MDEV-20377

### Important breakpoints
#### Replication
```
b MYSQL_BIN_LOG::write
b THD::binlog_query
b binlog_show_create_table
b send_event_to_slave if event_type == ANNOTATE_ROWS_EVENT
```
#### Common and errors
```
b mysql_parse
b my_error
b push_warning
b Diagnostics_area::set_error_status
```
### dbug_print_rec() for rec_t
```diff
diff --git a/storage/innobase/ut/ut0ut.cc b/storage/innobase/ut/ut0ut.cc
index 6d2b84625f7..65a2c9356e2 100644
--- a/storage/innobase/ut/ut0ut.cc
+++ b/storage/innobase/ut/ut0ut.cc
@@ -38,6 +38,7 @@ Created 5/11/1994 Heikki Tuuri
 #include <string>
 #include "log.h"
 #include "my_cpu.h"
+#include "rem0rec.h"
 
 /**********************************************************//**
 Returns the number of milliseconds since some epoch.  The
@@ -627,4 +628,42 @@ fatal_or_error::~fatal_or_error()
 
 } // namespace ib
 
+#ifndef DBUG_OFF
+const char * dbug_print_rec(const rec_t* rec, const rec_offs* offsets)
+{
+	rec_printer r(rec, offsets);
+	return r.str().c_str();
+}
+
+const char * dbug_print_rec(const rec_t* rec, ulint info, const rec_offs* offsets)
+{
+	rec_printer r(rec, info, offsets);
+	return r.str().c_str();
+}
+
+const char * dbug_print_rec(const dtuple_t* tuple)
+{
+	rec_printer r(tuple);
+	return r.str().c_str();
+}
+
+const char * dbug_print_rec(const dfield_t* field, ulint n)
+{
+	rec_printer r(field, n);
+	return r.str().c_str();
+}
+
+const char * dbug_print_rec(const rec_t* rec, dict_index_t* index)
+{
+	rec_offs	offsets_[REC_OFFS_NORMAL_SIZE];
+	rec_offs*	offsets		= offsets_;
+	rec_offs_init(offsets_);
+	mem_heap_t*	tmp_heap	= NULL;
+	offsets = rec_get_offsets(rec, index, offsets, true,
+				  ULINT_UNDEFINED, &tmp_heap);
+	rec_printer r(rec, offsets);
+	return r.str().c_str();
+}
+#endif /* !DBUG_OFF */
+
 #endif /* !UNIV_INNOCHECKSUM */
``