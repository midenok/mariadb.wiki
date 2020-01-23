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
```c++
  template<typename S>
  S* lex_strdup(const S &src)
  {
    S *dst= (S *) alloc_root(&mem_root, sizeof(S));
    if (!dst)
      return NULL;
    if (!src.str)
    {
      dst->str= NULL;
      dst->length= 0;
      return dst;
    }
    dst->str= (const char *) memdup_root(&mem_root, src.str, src.length + 1);
    if (!dst->str)
      return NULL;
    dst->length= src.length;
    return dst;
  }
```

### Table_ident::memdup
```c++
  bool memdup(MEM_ROOT *mem_root)
  {
    if (db.length)
    {
      db.str= (const char *) memdup_root(mem_root, db.str, db.length + 1);
      if (!db.str)
        return true;
    }
    if (table.length)
    {
      table.str= (const char *) memdup_root(mem_root, table.str, table.length + 1);
      if (!table.str)
        return true;
    }
    return false;
  }
```
### On performance schema
`-DDISABLE_PSI_FILE` disables GDB-unfriendly wrappers, but Performance Schema stops working (f.ex. `performance_schema.events_waits_history_long`).