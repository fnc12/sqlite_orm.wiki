```c++
struct statement_finalizer;
```
Utility class used to finalize prepared statement in its destructor. Works just like [std::lock_guard](http://en.cppreference.com/w/cpp/thread/lock_guard). Useful cause a storage can throw an exception and prepared statement must be finalized anyway.

# External links
[Finalize in SQLite.org](https://sqlite.org/c3ref/finalize.html)