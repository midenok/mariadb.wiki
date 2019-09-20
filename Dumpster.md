```c++
--- a/storage/innobase/include/data0data.h
+++ b/storage/innobase/include/data0data.h
@@ -545,6 +545,16 @@ struct dtuple_t {
        inserted or updated.
        @param[in]      index   index possibly with instantly added columns */
        void trim(const dict_index_t& index);
+       /** @return true if tuple is from history row */
+       bool vers_history_row() const
+       {
+               for (ulint i = 0; i < n_fields; i++) {
+                       if (fields[i].type.vers_sys_end()) {
+                               return fields[i].vers_history_row();
+                       }
+               }
+               return false;
+       }
 };
```