The CartoDB PostgreSQL extension is a module to load into each CartoDB user database to perform cartodb-specific security checks and event handling.

# Security checks

No user other than the superuser should be allowed to change `statement_timeout` for the session (SET statement_timeout disallowed).

# Events handling

CartoDB needs user tables to match certain structure criteria (See [[CartoDB-user-table]]) so the extension should provide a mean to enforce such structure everytime an attempt to change structure is encountered. The events we want some function to be called upon are:

| event                      | arguments to handler function         |
|----------------------------|---------------------------------------|
| RENAME table               | old and new name + oid of the table   |
| ADD/DROP/ALTER column      | oid of the table                      |
| DISABLE/DROP constraint    | oid of the table                      |
| DISABLE/DROP constraint    | oid of the table                      |
| DROP table                 | oid of the table                      |
| CREATE table               | oid of the table                      |

At this stage we don't need more than this, but the number of events and the number of arguments passed to the handler function may expand in the future, so the extension should be written in a way to easily allow that.

Some of the handler will need to act _after_ the statement is completed (CREATE TABLE, for example).