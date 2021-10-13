```c++
namespace sqlite_orm {
    namespace internal {
        template<class ...Ts>
        struct storage_t;
    }
}
```

Basic class used for interacting with sqlite database engine (libsqlite3). You do not have to create it explicitly with its constructor. Instead please use [[make_storage|make_storage]] function.

## Member functions

### CRUD
* [[get|storage_t::get]] - `SELECT * FROM` by primary key
* [[get_no_throw|storage_t::get_no_throw]] - `SELECT * FROM` by primary key without throwing an exception in not found case
* [[update|storage_t::update]] - `UPDATE` by primary key
* [[remove|storage_t::remove]] - `DELETE * FROM` by primary key 
* [[replace|storage_t::replace]] - `INSERT OR REPLACE` by primary key
* [[replace_range|storage_t::replace_range]] - `INSERT OR REPLACE` by primary key multiple rows within single query

### Non-CRUD
* [[insert|storage_t::insert]] - `INSERT INTO table (...) VALUES (...)`
* [[insert_range|storage_t::insert_range]] - `INSERT INTO table (...) VALUES (...), (...), (...) ...`
* [[update_all|storage_t::update_all]] - `UPDATE` without primary key
* [[get_all|storage_t::get_all]] - `SELECT * FROM` with or without conditions
* [[select|storage_t::select]] - `SELECT column FROM` with or without conditions
* [[remove_all|storage_t::remove_all]] - `DELETE * FROM` with or without conditions

### Aggregate functions
* [[count|storage_t::count]] - `SELECT COUNT(*) FROM` and `SELECT COUNT(column) FROM`
* [[avg|storage_t::avg]] - `SELECT AVG(column) FROM`
* [[group_concat|storage_t::group_concat]] - `SELECT GROUP_CONCAT(column) FROM`
* [[max|storage_t::max]] - `SELECT MAX(column) FROM`
* [[min|storage_t::min]] - `SELECT MIN(column) FROM`
* [[sum|storage_t::sum]] - `SELECT SUM(column) FROM`
* [[total|storage_t::total]] - `SELECT TOTAL(column) FROM`

### Utility

* [[dump|storage_t::dump]] - Create a string representation of an object
* [[drop_table|storage_t::drop_table]] - `DROP TABLE table`
* [[changes|storage_t::changes]] - `sqlite3_changes()`
* [[total_changes|storage_t::total_changes]] - `sqlite3_total_changes()`
* [[sync_schema|storage_t::sync_schema]] - Check db schema equality and fix if something is wrong
* [[sync_schema_simulate|storage_t::sync_schema_simulate]] - Returns the same result as `sync_schema` does but doesn't perform any changes in the db
* [[current_timestamp|storage_t::current_timestamp]] - `SELECT CURRENT_TIMESTAMP`
* [[last_insert_rowid|storage_t::last_insert_rowid]] - `last_insert_rowid()`
* [[iterate|storage_t::iterate]] - Get STL compatible container
* [[table_names|storage_t::table_names]] - Get `std::vector<std::string>` of actual table names in database
* [[open_forever|storage_t::open_forever]] - Open database connection and never close it. Useful for multithreaded access

### Transactions

* [[transaction|storage_t::transaction]] - Implicit transaction with a lambda
* [[begin_transaction|storage_t::begin_transaction]] - `BEGIN TRANSACTION`
* [[commit|storage_t::commit]] - `COMMIT`
* [[rollback|storage_t::rollback]] - `ROLLBACK`
* [[transaction_guard|storage_t::transaction_guard]] - Guard class that begins a transaction and rollbacks/commits it on destroy

### Child classes

#### pragma_t

* [[user_version|storage_t::pragma_t::user_version]] - `PRAGMA user_version`
* [[synchronous|storage_t::pragma_t::synchronous]] - `PRAGMA synchronous`