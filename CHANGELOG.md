# sea5kg-sqlite3-wrapper Changelog

## [v0.2.0] - 2026-12-?? (2026 Dec ??)

- Removed deprecated versions 'select_rows' and 'select_sum_or_count'
- Hidden construction method of database_file, leave only static methods database_file::create*

## [v0.1.2] - 2026-12-16 (2026 Dec 16)

- Fixed logic has_error
- Fixed compilation for windows (g++-mingw)
- Added transaction on install_updates
- Replaced 'sqlite3_close' to 'sqlite3_close_v2'
- Improved 'rows_iterator': Added default destructor, Added method 'is_null', Fixed method 'as_string'
- Added methods for transactions: 'begin_transaction', 'commit', 'rollback', 'is_in_transaction'. Also improved 'execute_query'
- Added check previous error in '::open('
- Fixed removing database on close from list of opened databases
- Added new class 'query_param'
- Extended 'contains_table' new argument error if return false
- Added check chain updates on open database with error
- Removed unused 'weight' from database_update
- Fixed unicode symbols in '__file_exists', '__dir_exists', '__make_dir' and redesign to std::filesystem
- Uncommented error in select_rows when try on not opened database
- Extended rows_iterator 'as_int64', 'as_double', 'column_count'
- Fixed work with unicode paths
- Added new method 'select_sum_or_count' with parameters and old method marked as deprecated. Redesign using to a new method.
- Added rollback on open (if database is alien and on some update has error rollback all changes)
- Added new method 'execute_query' with parameters and old method marked as deprecated. Redesign using to a new method.
- Added limit first 200 symbols for a print original sql query in errors
- Renamed 'execute_query' to 'execute_queries'. Added new method 'execute_query' with parameters.
- Added 'SQLITE_OPEN_FULLMUTEX' on open sqlite database file.
- Added wrappers for a constructor 'create', 'create_by_path', 'create_in_temp_dir', 'create_in_memory', 'create_temporary'. Added a new mode for work with sqlite.

## [v0.1.1] - 2026-09-22 (2026 Sept 22)

- Redesign 'select_rows'
- Merged minor changes from ctf01d

## [v0.1.0] - 2026-09-03 (2026 Sept 09)

- Added first implementation
