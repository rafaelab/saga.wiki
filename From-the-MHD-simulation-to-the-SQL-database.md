The conversion between the RAMSES output script and the SQLite 3 database should be done offline, from a snapshot of the MHD simulation at a given redshift (usually z=0).

To prepare the SQL file one should use the following statements:
```
// prepare insert statements...
char insert_table_sql[256];
sprintf(insert_table_sql, "INSERT INTO %s VALUES (?1, ?2, ?3, ?4, ?5)", sqlite_tablename);
sqlite3_stmt* insert_stmt;
sqlite3_prepare_v2(db, insert_table_sql, strlen(insert_table_sql), &insert_stmt, NULL);
char insert_tree_sql[256];
sprintf(insert_tree_sql, "INSERT INTO %s VALUES (?1, ?2, ?3, ?4, ?5, ?6, ?7)", sqlite_treename);
sqlite3_stmt* insert_tree_stmt;
sqlite3_prepare_v2(db, insert_tree_sql, strlen(insert_tree_sql), &insert_tree_stmt, NULL);
```
To add the magnetic field and density into the database:
```
// insert the values to the table
sqlite3_bind_int(insert_stmt, 1, leaf_count);
sqlite3_bind_double(insert_stmt, 2, rho);
sqlite3_bind_double(insert_stmt, 3, Bx);
sqlite3_bind_double(insert_stmt, 4, By);
sqlite3_bind_double(insert_stmt, 5, Bz);
sqlite_re = sqlite3_step(insert_stmt);
if( sqlite_re != SQLITE_DONE ) {
    sqlite3_free(sqlite_err);
    throw std::runtime_error("Can't insert a row to Cell.");
}
sqlite3_reset(insert_stmt);
```
