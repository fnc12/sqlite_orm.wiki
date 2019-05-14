This is a very beginning of defining a code style of the lib
1) Use `using` instead of `typedef` - `using` is more readable
2) Class can have `super` alias in its' score only to its' superclass. Otherwise give it a different name
3) Curly braces after `if`, `for` and `while` must be put on the same line not on the next one - same code less lines
4) All classes/structs are named with lowercase with underscore just like std's ones - one of `sqlite_orm`'s goals is to look like it is a part of stdlib: `storage_t`, `table_type`, `statement_binder`
5) private variables are named with camelcase: `needQuotes`, `compositeKeyColumnNames`
6) public functions are named just like classes: `begin`, `make_table`, `bind`
7) every `#include` from stdlib must have a list of functions/classes from it which are used in a current source file. These lists must be actual to keep includes in actual state and remove excess once they are not required: `#include <string>   //  std::string`, `#include <cstddef>  //  std::nullptr_t`, `#include <algorithm>    //  std::find_if`