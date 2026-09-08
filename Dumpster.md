### Push warning once
```c++
    if (!thd->get_stmt_da()->has_sql_condition(WARN_VERS_SLOW_ROW_END))
      push_warning_printf(thd, Sql_condition::WARN_LEVEL_NOTE,
                          WARN_VERS_SLOW_ROW_END,
                          ER_THD(thd, WARN_VERS_SLOW_ROW_END),
                          s->table_name.str);
```
### Untitled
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

### make_backup_names()
```c++
static
bool make_backup_name(THD *thd, TABLE_LIST *orig, TABLE_LIST *res)
{
  char res_name[NAME_LEN + 1];
  static const LEX_CSTRING pre= { backup_file_prefix, strlen(backup_file_prefix) };
  static const size_t name_trim= NAME_LEN - pre.length - 1 - 3;
  strcpy(res_name, pre.str);
  strncpy(res_name + pre.length, orig->table_name.str, name_trim);
  size_t len= std::min(name_trim, orig->table_name.length + pre.length);
  bzero(res_name + len, NAME_LEN - len + 1);
  LEX_CSTRING n= { res_name, len };
  for (int i= 0; i < 1000; ++i)
  {
    DBUG_ASSERT(strlen(res_name) == n.length);
    if (!thd->mdl_context.is_lock_owner(MDL_key::TABLE, orig->db.str, res_name,
                                        MDL_SHARED))
    {
      res->init_one_table(&orig->db, &n, &n, TL_WRITE);
      if (thd->mdl_context.try_acquire_lock(&res->mdl_request))
        return true;
      if (res->mdl_request.ticket)
      {
        if (!ha_table_exists(thd, &res->db, &n))
          break;
        thd->mdl_context.set_lock_duration(res->mdl_request.ticket, MDL_EXPLICIT);
        thd->mdl_context.release_lock(res->mdl_request.ticket);
      }
    }
    n.length= sprintf(res_name + len, "-%d", i);
    if (n.length < 1)
      return true;
    n.length+= len;
  }
  if (!res->mdl_request.ticket)
    return true;
  if (thd->mdl_context.upgrade_shared_lock(res->mdl_request.ticket, MDL_EXCLUSIVE,
                                           thd->variables.lock_wait_timeout))
    return true;
  res->table_name.str= strmake_root(thd->mem_root,
                                    LEX_STRING_WITH_LEN(res->table_name));
  if (!res->table_name.str)
  {
    my_error(ER_OUT_OF_RESOURCES, MYF(0));
    return true;
  }
  res->alias.str= res->table_name.str;
  return false;
}
```

### Dump values in InnoDB SQL
```diff
diff --git a/storage/innobase/row/rename_constraint_ids.sql b/storage/innobase/row/rename_constraint_ids.sql
index 408f89e4a95..3c344d045c2 100644
--- a/storage/innobase/row/rename_constraint_ids.sql
+++ b/storage/innobase/row/rename_constraint_ids.sql
@@ -10,6 +10,10 @@ R"===(PROCEDURE RENAME_CONSTRAINT_IDS () IS
   id_len INT;
   offset INT;
   found INT;
+
+  DECLARE FUNCTION my_func;
+  DECLARE CURSOR c IS
+  SELECT INSTR(ID, ')===" "\xFF" R"===(') FROM SYS_FOREIGN;
   BEGIN
   found := 1;
   old_db_name_len := INSTR(:old_table_name, '/')-1;
@@ -69,4 +73,13 @@ R"===(PROCEDURE RENAME_CONSTRAINT_IDS () IS
   WHERE REF_NAME = :old_table_name
     AND TO_BINARY(REF_NAME)
       = TO_BINARY(:old_table_name);
+
+  OPEN c;
+WHILE 1 = 1 LOOP
+  FETCH c INTO my_func();
+  IF c % NOTFOUND THEN
+    EXIT;
+  END IF;
+END LOOP;
+CLOSE c;
 END;)==="
diff --git a/storage/innobase/row/row0mysql.cc b/storage/innobase/row/row0mysql.cc
index 396816abb45..68e39e98ba7 100644
--- a/storage/innobase/row/row0mysql.cc
+++ b/storage/innobase/row/row0mysql.cc
@@ -2540,6 +2540,25 @@ row_delete_constraint(
        return(err);
 }

+static
+ibool
+my_funx(
+       void*           row,            /*!< in: sel_node_t* */
+       void*           user_arg)       /*!< in: pointer to ib_vector_t */
+{
+       sel_node_t*     sel_node;
+       que_node_t*     exp;
+       dfield_t*       dfield;
+       fts_string_t    str;
+
+       sel_node = static_cast<sel_node_t*>(row);
+       exp = sel_node->select_list;
+
+       dfield = que_node_get_val(exp);
+       return(TRUE);
+}
+
+
 /*********************************************************************//**
 Renames a table for MySQL.
 @return error code or DB_SUCCESS */
@@ -2733,6 +2752,9 @@ row_rename_table_for_mysql(
                pars_info_add_int4_literal(info, "new_is_tmp",
                                           (fk == RENAME_FK) && new_is_tmp);

+       pars_info_bind_function(info, "my_func", my_funx, 0);
+
+
                err = que_eval_sql(
                        info,
 #include "rename_constraint_ids.sql"
```
### rec_printer for human unfriendly row printing
```diff
--- storage/innobase/lock/lock0lock.cc
+++ storage/innobase/lock/lock0lock.cc
@@ -4487,6 +4487,8 @@ static void lock_rec_print(FILE* file, const lock_t* lock, mtr_t& mtr)

                        putc(' ', file);
                        rec_print_new(file, rec, offsets);
+                       rec_printer r(rec, offsets);
+                       fprintf(file, "\n%s", r.str().c_str());
                }

                putc('\n', file);
```