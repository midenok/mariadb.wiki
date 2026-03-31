### Useful examples
#### Table/index scan
```c++
bool mysql_ha_read(THD *thd, TABLE_LIST *tables,
                   enum enum_ha_read_modes mode, const char *keyname,
                   List<Item> *key_expr,
                   enum ha_rkey_function ha_rkey_mode, Item *cond,
                   ha_rows select_limit_cnt, ha_rows offset_limit_cnt)
...
  table->file->init_table_handle_for_HANDLER();

  for (num_rows=0; num_rows < select_limit_cnt; )
  {
    switch (mode) {
    case RNEXT:
      if (table->file->inited != handler::NONE)
      {
        if ((error= table->file->can_continue_handler_scan()))
          break;
        if (keyname)
        {
          /* Check if we read from the same index. */
          DBUG_ASSERT((uint) keyno == table->file->get_index());
          error= table->file->ha_index_next(table->record[0]);
        }
        else
          error= table->file->ha_rnd_next(table->record[0]);
        break;
      }
...
```
#### Index seek
```c++
int handler::check_duplicate_long_entry_key(const uchar *new_rec, uint key_no)
{
  int result;
...
  KEY *key_info= table->key_info + key_no;
  uchar ptr[HA_HASH_KEY_LENGTH_WITH_NULL];
...
  if (skip_self)
    position(table->record[0]);

  key_copy(ptr, new_rec, key_info, key_info->key_length, false);

  result= lookup_handler->ha_index_init(key_no, 0);
  if (result)
    DBUG_RETURN(result);
...
  store_record(table, file->lookup_buffer);
  result= lookup_handler->ha_index_read_map(table->record[0], ptr,
                                            HA_WHOLE_KEY, HA_READ_KEY_EXACT);
  if (result)
    goto end;

...
  do
  {
...
      lookup_handler->position(table->record[0]);
      if (skip_self && !memcmp(ref, lookup_handler->ref, ref_length))
      {
        skip_self= false; // cannot happen twice, so let's save a memcpy
        continue;
      }
      result= HA_ERR_FOUND_DUPP_KEY;
      table->file->lookup_errkey= key_no;
      memcpy(table->file->dup_ref, lookup_handler->ref, ref_length);
      goto end;
    }
  }
  while (!(result= lookup_handler->ha_index_next_same(table->record[0], ptr,
                                                      key_info->key_length)));

end:
  if (result == HA_ERR_END_OF_FILE || result == HA_ERR_KEY_NOT_FOUND)
    result= 0;

  restore_record(table, file->lookup_buffer);
...
  lookup_handler->ha_index_end();
  DBUG_RETURN(result);
}
```
#### How to select columns (see function code for select->quick)
```c++
static ha_rows find_all_keys(THD *thd, Sort_param *param, SQL_SELECT *select,
                             SORT_INFO *fs_info,
                             IO_CACHE *buffpek_pointers,
                             IO_CACHE *tempfile,
                             Bounded_queue<uchar, uchar> *pq,
                             ha_rows *found_rows)
{
...
  save_read_set=  sort_form->read_set;
  save_write_set= sort_form->write_set;

  /* Set up temporary column read map for columns used by sort */
  DBUG_ASSERT(save_read_set != &sort_form->tmp_set);
  bitmap_clear_all(&sort_form->tmp_set);
  sort_form->column_bitmaps_set(&sort_form->tmp_set, &sort_form->tmp_set);
...
  sort_form->file->column_bitmaps_signal();
}
```
#### Read first row
```c++
int handler::read_first_row(uchar * buf, uint primary_key)
{
  int error;
  DBUG_ENTER("handler::read_first_row");

  /*
    If there is very few deleted rows in the table, find the first row by
    scanning the table.
    TODO remove the test for HA_READ_ORDER
  */
  if (stats.deleted < 10 || primary_key >= MAX_KEY ||
      !(index_flags(primary_key, 0, 0) & HA_READ_ORDER))
  {
    if (likely(!(error= ha_rnd_init(1))))
    {
      error= ha_rnd_next(buf);
      const int end_error= ha_rnd_end();
      if (likely(!error))
        error= end_error;
    }
  }
  else
  {
    /* Find the first row through the primary key */
    if (likely(!(error= ha_index_init(primary_key, 0))))
    {
      error= ha_index_first(buf);
      const int end_error= ha_index_end();
      if (likely(!error))
        error= end_error;
    }
  }
  DBUG_RETURN(error);
}
```