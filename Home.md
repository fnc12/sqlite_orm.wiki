`sqlite_orm` is a powerful lightweight sqlite3 ORM library for C++14. All library classes and functions are located behind `sqlite_orm` namespace. Example: `sqlite_orm::make_storage`.

# Tutorials

- [[Making a storage|Making a storage]]
- [[FAQ|FAQ]]

# Functions

- [[make_storage|make_storage]]
- [[make_table|make_table]]
- [[make_column|make_column]]
- [[values|values]]
- [[get_orm_error_category|get_orm_error_category]]
- [[get_sqlite_error_category|get_sqlite_error_category]]
- [[generated_always_as|generated_always_as]]
- [[as|as]]
- [[foreign_key|foreign_key]]
- [[unique|unique]]
- [[primary_key|primary_key]]
- [[default_value|default_value]]
- [[check|check]]

# Classes

- [[storage_t|internal::storage_t]]
- [[pragma_t|internal::pragma_t]]
- [[orm_error_category|orm_error_category]]
- [[sqlite_error_category|sqlite_error_category]]
- [[type_printer|type_printer]]

# Features

- [[Built in functions: core, aggregate, date&time and math functions|Built in functions]]
- [[User defined functions|User defined functions]]
- [[Raw INSERT|Raw-insert]]
- [[Triggers|Triggers]]

# For contributors

- [[Contribution guide|Contribution guide]]
- [[statement_finalizer|statement_finalizer]]