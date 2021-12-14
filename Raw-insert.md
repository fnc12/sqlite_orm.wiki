### Version available: v1.7

`sqlite_orm` has several ways of inserting data into database tables:
- `storage.insert(const T &)` - CRUD insert which requires an object, skips primary key columns and returns [sqlite3_last_insert_rowid](https://www.sqlite.org/c3ref/last_insert_rowid.html);
- `storage.insert(const T &, columns(...))` - explicit CRUD insert where `columns` is a set of members to insert and also returns [sqlite3_last_insert_rowid](https://www.sqlite.org/c3ref/last_insert_rowid.html);
- `storage.replace(const T &)` - CRUD insert which requires an object and inserts all columns using `REPLACE INTO ...` query and does not returns anything.

These options cannot cover all cases of [`INSERT` query](https://www.sqlite.org/lang_insert.html) and that is why raw insert feature exists in `sqlite_orm`. Raw insert allows specifying more details just like raw select.

Example of simple insert:
```sql
INSERT INTO users (id, name) 
VALUES(5, 'Little Mix')
```
will be
```c++
storage.insert(into<User>(), 
               columns(&User::id, &User::name), 
               values(std::make_tuple(5, "Little Mix")));
```

Also raw insert allows inserting two one more values within one query:
```sql
INSERT INTO singers (name) 
VALUES ('Sofia Reyes')('Kungs')
```
will be
```c++
storage.insert(into<Singer>(), 
               columns(&Singer::name), 
               values(std::make_tuple("Sofia Reyes"), std::make_tuple("Kungs")));
```
Also raw insert allows adding `DEFAULT VALUES` explicitly:
```sql
INSERT INTO users 
DEFAULT VALUES
```
will be
```c++
storage.insert(into<Singer>(), 
               default_values());
```
And one of the most powerful abilities of raw insert feature:
```sql
INSERT INTO artists_backup 
SELECT ArtistId, Name
FROM artists;
```
will be
```c++
storage.insert(into<ArtistBackup>(),
               select(columns(&Artist::id, &Artist::name)));
```

One can use raw insert prepared statement also:
```c++
auto statement = storage.prepare(insert(into<Singer>(), default_values()));
storage.execute(statement);
```

## Note:

Return type of raw insert is `void` but it will be changed once `RETURNING` feature is merged. `RETURNING` is planned to be available within raw insert API and return `std::vector<std::tuple<...>>`. Right now `RETURNING` feature is not available.

# External links

* [`INSERT` on sqlite.org](https://www.sqlite.org/lang_insert.html)