```c++
struct st_my_thread_var
{
  int thr_errno;
  mysql_cond_t suspend;
  mysql_mutex_t mutex;
  struct st_my_thread_var *next,**prev;
  mysql_mutex_t * volatile current_mutex;
  mysql_cond_t * volatile current_cond;
  void *keycache_link;
  void *keycache_file;
  void *stack_ends_here;
  safe_mutex_t *mutex_in_use;
  pthread_t pthread_self;
  my_thread_id id, dbug_id;
  int volatile abort;
  uint lock_type; /* used by conditional release the queue */
  my_bool init;
#ifndef DBUG_OFF
  void *dbug;
  char name[THREAD_NAME_SIZE+1];
#endif
};
```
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
### Check that vfield is part of key
```diff
diff --git a/sql/sql_bitmap.h b/sql/sql_bitmap.h
index 02dc8198c7c..28833292c16 100644
--- a/sql/sql_bitmap.h
+++ b/sql/sql_bitmap.h
@@ -116,6 +116,15 @@ template <uint width> class Bitmap
   {
     return buffer[bit_index(n)] & bit_mask(n);
   }
+  bool is_set() const
+  {
+    for (uint i= 0; i < ARRAY_ELEMENTS; ++i)
+    {
+      if (buffer[i] != 0)
+        return true;
+    }
+    return false;
+  }
   void set_prefix(uint prefix_size)
   {
     set_if_smaller(prefix_size, width);
diff --git a/storage/innobase/handler/handler0alter.cc b/storage/innobase/handler/handler0alter.cc
index ceda6187374..ab0ba5b5d3d 100644
--- a/storage/innobase/handler/handler0alter.cc
+++ b/storage/innobase/handler/handler0alter.cc
@@ -1740,6 +1740,12 @@ instant_alter_column_possible(
                }
        }

+       for (Field **vf= altered_table->vfield; vf && *vf; vf++) {
+               if ((*vf)->part_of_key.is_set()) {
+                       return false;
+               }
+       }
+
        return true;
 }
```
### On performance schema
`-DDISABLE_PSI_FILE` disables GDB-unfriendly wrappers, but Performance Schema stops working (f.ex. `performance_schema.events_waits_history_long`).