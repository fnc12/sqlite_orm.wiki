```
template<class ...Ts>
struct storage_t;
```

Basic class used for interacting with sqlite database engine (libsqlite3). You do not have to create it explicitly with its constructor. Instead please use [[make_storage|make_storage]] function.