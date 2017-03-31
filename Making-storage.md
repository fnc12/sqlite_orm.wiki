# How to make storage properly

Making storage is a very first line of code from `sqlite_orm` you have to write. Making of a storage is performed using [[make_storage|make_storage]] function call. In this call you have to tell `sqlite_orm` what tables and columns you need to access in runtime and filename where you want to store database or where it is already located if it is. 

### Hint
```
If you want to store sqlite database in memory just use ":memory:" or empty string instead of filename.
```

During making a storage you actually need to specify a database schema. You can ask `sqlite3` shell to print out your database schema with `.schema` of `.fullschema` command. For example let's see what output we get for readme with users and user types:

`.schema`

Output:

```
CREATE TABLE users ( id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL , first_name TEXT NOT NULL , last_name TEXT NOT NULL , birth_date INTEGER NOT NULL , image_url TEXT , type_id INTEGER NOT NULL , gender TEXT NOT NULL );
CREATE TABLE user_types ( id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL , name TEXT NOT NULL , comment TEXT DEFAULT 'user' NOT NULL );
```

`.schema` sqlite command just shows exact command you wrote during creating existing tables. So making storage is the same but in C++.

For example to make storage for schema written above we have to write code like this:
```c++
using namespace sqlite_orm;
auto storage = make_storage("db.sqlite",
                            make_table("users",
                                       make_column("id",
                                                   &User::id,
                                                   autoincrement(),
                                                   primary_key()),
                                       make_column("first_name",
                                                   &User::firstName),
                                       make_column("last_name",
                                                   &User::lastName),
                                       make_column("birth_date",
                                                   &User::birthDate),
                                       make_column("image_url",
                                                   &User::imageUrl),
                                       make_column("type_id",
                                                   &User::typeId),
                                       make_column("gender",
                                                   &User::gender)),
                            make_table("user_types",
                                       make_column("id",
                                                   &UserType::id,
                                                   autoincrement(),
                                                   primary_key()),
                                       make_column("name",
                                                   &UserType::name),
                                       make_column("comment",
                                                   &UserType::comment,
                                                   default_value("user"))));
```

First argument `"db.sqlite"` means that storage expect to find and store database file at this location. If there is no file at this location with a given schema you have to either create it with SQLite client or call [[sync_schema|storage_t::sync_schema]] storage member function. If you pass `":memory:"` or `""` as first parameter there won't be any file - just in memory database which will be cleared once a process of your app is over.

You can create two different storages with different schemas and they will work independently.

# External links
[Shell commands in SQLite](https://sqlite.org/cli.html)