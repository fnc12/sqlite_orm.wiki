```c++
int user_version();

void user_version(int value);
```

Gets and sets `user_version` PRAGMA value from sqlite database.

# Return value

First overload returns `PRAGMA user_version`.

Second overload returns nothing. It just calls `PRAGMA user_version = %value%`.

# Example

```c++
struct Entry {
    int id;
    std::string uniqueColumn;
    std::shared_ptr<std::string> nullableColumn;
};
auto storage = make_storage("unique.sqlite",
                            make_table("unique_test",
                                       make_column("id",
                                                   &Entry::id,
                                                   primary_key(),
                                                   autoincrement()),
                                       make_column("unique_text",
                                                   &Entry::uniqueColumn,
                                                   unique()),
                                       make_column("nullable_text",
                                                   &Entry::nullableColumn)));
storage.sync_schema();
storage.remove_all<Entry>();

std::cout << "user version = " << storage.user_version() << std::endl;
storage.user_version(storage.user_version() + 1);
std::cout << "new user version = " << storage.user_version() << std::endl;
```