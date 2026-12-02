# SQL Assignments 2022

A collection of SQLite coursework assignments covering database design, joins, aggregation, views, triggers, and audit logging. The exercises use the included **Chinook** music database and a separate **office** database.

## Included work

### Chinook database exercises

`Exercise 2 -Queries SQL` contains SQL for the Chinook database, including:

- joining artists and albums
- counting and filtering albums per artist
- finding artists without albums
- ranking artists and limiting results
- listing tracks for a selected album artist
- joining employee records to show reporting relationships
- creating a view of employee-customer counts
- preventing duplicate media types with a trigger
- recording track insert, update, and delete operations in an audit table

A matching DB Browser for SQLite project is available in `chinook.sqbpro`, and the database itself is stored in `chinook.db`.

### Office database exercise

`Exercise 1 SQL.sqbpro` contains table, insert, and trigger examples for an office-style database. The exercise demonstrates:

- creating employer and software tables
- recording software requests
- maintaining a software installation count
- incrementing counts for pending requests
- decrementing counts when a request is marked invalid
- `AUTOINCREMENT` primary keys and foreign-key-related fields

The related SQLite database is `office.db`.

## Repository structure

```text
.
├── chinook.db                  # SQLite database used by the Chinook exercises
├── chinook.sqbpro              # DB Browser for SQLite project for chinook.db
├── Exercise 2 -Queries SQL     # Chinook joins, aggregation, views, and triggers
├── office.db                   # SQLite database used by the office exercise
└── Exercise 1 SQL.sqbpro       # Office tables and trigger exercises
```

## Requirements

- [DB Browser for SQLite](https://sqlitebrowser.org/) or another SQLite client
- SQLite support for triggers and views

No application framework or external Python package is required.

## How to run

### DB Browser for SQLite

1. Open `chinook.db` or `office.db` in DB Browser for SQLite.
2. Open the SQL tab.
3. Open or paste the contents of `Exercise 2 -Queries SQL` or `Exercise 1 SQL.sqbpro`.
4. Execute the relevant statements individually or in order.

The `.sqbpro` files preserve workspaces and saved SQL for DB Browser for SQLite. Because they store database paths from the original development environment, opening them may require selecting the included `.db` file if the recorded absolute path is unavailable.

### SQLite CLI

A Chinook exercise can be loaded with:

```bash
sqlite3 chinook.db < "Exercise 2 -Queries SQL"
```

Run statements from the office project selectively; `Exercise 1 SQL.sqbpro` is an XML-based SQLite Browser project containing SQL plus workspace metadata, not a plain SQL script.

## Key SQL concepts demonstrated

- inner joins and self joins
- aggregate functions and `GROUP BY`
- `HAVING` and ordered result sets
- subqueries and `NOT IN`
- limiting and ranking records
- views
- `CREATE TABLE` and `INSERT`
- `BEFORE INSERT` validation
- `AFTER INSERT`, `AFTER UPDATE`, and `AFTER DELETE` triggers
- audit-table-style change tracking

## Limitations

- These files are coursework exercises rather than a standalone application or reusable SQL library.
- Some statement names and test data are exercise-specific.
- The files contain examples and test statements; not every block is intended to be run repeatedly against the same database.
- The Chinook exercise includes a test trigger and audit setup that modifies database state.
- The `.sqbpro` files contain absolute database paths from the original local machine.
- The repository has no automated SQL tests or migration tooling.
- No license is currently included, so reuse rights are not declared.

## Review suggestions

Reviewing the repository is easiest in this order:

1. Open `chinook.db` and inspect the existing tables.
2. Run the queries in `Exercise 2 -Queries SQL` individually.
3. Open `chinook.sqbpro` to see the saved DB Browser workspace.
4. Open `office.db` and review the trigger exercise in `Exercise 1 SQL.sqbpro`.

## Author

**Sheikh Zeeshan**

- GitHub: https://github.com/sheikhzeeshan10
