```
struct autoincrement;
```
Class with no functionality inside used to indicate whether column has `AUTOINCREMENT` feature. Used as argument in [[make_column|make_column]] function call.

# Notes

- `autoincrement` can be mixed with [[primary_key|primary_key]] and other column options in [[make_column|make_column]] call and order doesn't matter.

# Example

```
struct Employee {
    int id;
    std::string name;
    int age;
    std::shared_ptr<std::string> address;   //  optional
    std::shared_ptr<double> salary; //  optional
};

using namespace sqlite_orm;
auto storage = make_storage("make_storage_example.sqlite",
                            make_table("COMPANY",
                                       make_column("ID",
                                                   &Employee::id,
                                                   primary_key(),
                                                   autoincrement()),
                                       make_column("NAME",
                                                   &Employee::name),
                                       make_column("AGE",
                                                   &Employee::age),
                                       make_column("ADDRESS",
                                                   &Employee::address),
                                       make_column("SALARY",
                                                   &Employee::salary)));
```

# External links

- [AUTOINCREMENT on SQLite.org](http://sqlite.org/autoinc.html) 