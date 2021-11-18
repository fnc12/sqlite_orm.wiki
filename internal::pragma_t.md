```c++
namespace sqlite_orm {
    namespace internal {
        struct pragma_t;
    }
}
```
Helper class used for accessing to [`PRAGMA`](https://www.sqlite.org/pragma.html) fields inside SQLite database. You don't have to create instances of `pragma_t` by yourself. You get `pragma` field from storage instead:
```c++
auto storage = make_storage(...);
storage.pragma.busy_timeout(500);
```
## Member functions
* [[busy_timeout|pragma_t::busy_timeout]]
* [[journal_mode|pragma_t::journal_mode]]
* [[synchronous|pragma_t::synchronous]]
* [[user_version|pragma_t::user_version]]
* [[auto_vacuum|pragma_t::auto_vacuum]]
* [[integrity_check|pragma_t::integrity_check]]
* [[application_id|pragma_t::application_id]]