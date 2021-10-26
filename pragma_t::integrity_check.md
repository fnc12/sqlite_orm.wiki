(1)
```c++
std::vector<std::string> integrity_check();
```
(2)
```c++
std::vector<std::string> integrity_check(int n);
```
(3)
```c++
template<class T>
std::vector<std::string> integrity_check(T table_name);
```
`integrity_check` is a member function of [[pragma_t|internal::pragma_t]] class and is used to call [`PRAGMA integrity_check`](https://www.sqlite.org/pragma.html#pragma_integrity_check). Originally SQLite has three options to call `integrity_check`:
* `PRAGMA integrity_check`
* `PRAGMA integrity_check(N)`
* `PRAGMA integrity_check(TABLENAME)`

The first overload calls the first option, the second overload calls the second one and the third overload calls the third one.

The first overload is the shortest and the simplest:
```c++
auto checkResult = storage.pragma.integrity_check();  // decltype(checkResult) is std::vector<std::string>
```
Usually `integrity_check` returns one row with 'ok' string so getting a string may be enough. But when database is corrupted `integrity_check` can return more than one row so the best way is to obtain results as a vector of strings:
```c++
auto checkResult = storage.pragma.integrity_check();
```
The second overload calls `PRAGMA integrity_check(N)` where `N` is `int` argument you pass. 

Example:
```c++
auto result = storage.pragma.integrity_check(10);  // decltype(result) is std::vector<std::string>
```

The third overload calls `PRAGMA integrity_check(TABLENAME)` where `TABLENAME` is the only argument you pass. It has a template type so you can pass any object which has `std::ostream& std::operator<<` overload. The simplest options are `std::string`, [`std::string_view`](https://en.cppreference.com/w/cpp/string/basic_string_view) or C string literal (`const char*`). 

Example:
```c++
auto result = storage.pragma.integrity_check("users");  // decltype(result) is std::vector<std::string>
```

# External links
* [integrity_check on sqlite.org](https://www.sqlite.org/pragma.html#pragma_integrity_check)