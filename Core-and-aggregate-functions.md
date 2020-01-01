Here you can find tables with functions in SQLite and their `sqlite_orm` availability status.
* `master` ✅ means that function is available in `master` branch
* `dev` ⚠️ means that function is available in `dev` branch
* `none` ⛔️ means that function is not available in either branch

### Aggregate functions

|Name|Availability|
|---|---|
|AVG|master ✅|
|COUNT|master ✅|
|MAX|master ✅|
|MIN|master ✅|
|SUM|master ✅|
|GROUP_CONCAT|master ✅|

### Core functions

|Name|Availability|
|---|---|
|abs|master ✅|
|changes|master ✅|
|char|master ✅|
|coalesce|master ✅|
|glob|master ✅|
|hex|none ⛔️|
|ifnull|none ⛔️|
|instr|none ⛔️|
|last_insert_rowid|none ⛔️|
|length|master ✅|
|like|master ✅|
|likelihood|none ⛔️|
|likely|none ⛔️|
|load_extension|none ⛔️|
|lower|master ✅|
|ltrim|master ✅|
|max|master ✅|
|min|master ✅|
|nullif|none ⛔️|
|printf|none ⛔️|
|quote|none ⛔️|
|random|master ✅|
|randomblob|none ⛔️|
|replace|none ⛔️|
|round|none ⛔️|
|rtrim|master ✅|
|soundex|none ⛔️|
|sqlite_compileoption_get|none ⛔️|
|sqlite_compileoption_used|none ⛔️|
|sqlite_offset|none ⛔️|
|sqlite_source_id|none ⛔️|
|sqlite_version|none ⛔️|
|substr|master ✅|
|total_changes|none ⛔️|
|trim|master ✅|
|typeof|none ⛔️|
|unicode|none ⛔️|
|unlikely|none ⛔️|
|upper|master ✅|
|zeroblob|master ✅|

### Date and time functions

|Name|Availability|
|---|---|
|date|master ✅|
|time|none ⛔️|
|datetime|master ✅|
|julianday|master ✅|
|strftime|none ⛔️|

### External links
* [Core functions in SQLite](https://www.sqlite.org/lang_corefunc.html)
* [Date and time functions in SQLite](https://www.sqlite.org/lang_datefunc.html)
* [Aggregate functions in SQLite](https://www.sqlite.org/lang_aggfunc.html)