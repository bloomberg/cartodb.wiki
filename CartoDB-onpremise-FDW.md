# CartoDB onpremise FDW guide

in this guide data from an external database is going to be rendered using maps api. SQLlite is used to simplify setup but any database (or datasource) is supported if a FDW for postgres is available

## before start

In order to access postgres you need to login in the internal cartodb container

First login in the VM

```
ssh ubuntu@onpremise_ip
# pass: ubuntu
```

after that login in the container:

```
cartodb-ctl -c
```

## setup external database

In a real case this database is already set, for this example a new database is created:

```
# sqlite3 /tmp/test.db
SQLite version 3.8.5 2014-08-15 22:37:57
Enter ".help" for usage hints.
sqlite> CREATE TABLE test (a int);
sqlite> insert into test values (10);
sqlite> insert into test values (10);
sqlite> insert into test values (10);
```

## FDW setup in CartoDB

Login into the database with postgres with the user your are using in cartodb. In order to know the database name you can do:

```
#psql -U postgres cartodb_production -c "select database_name from users where username = 'YOURUSERNAME'";
                      database_name
----------------------------------------------------------
 cartodb_dev_user_b7861beb-21d4-46bc-ae00-5f09f77701a6_db
```

connect to the database

```
psql -U postgres cartodb_dev_user_b7861beb-21d4-46bc-ae00-5f09f77701a6_db
```

add FDW extension (this changes if you are not using sqlite) and create the FDW table. Each FDW documents the way the external table can be created

```
cartodb_dev_user_b7861beb-21d4-46bc-ae00-5f09f77701a6_db=# CREATE EXTENSION sqlite_fdw;
CREATE EXTENSION

cartodb_dev_user_b7861beb-21d4-46bc-ae00-5f09f77701a6_db=# 
CREATE SERVER sqlite_server
FOREIGN DATA WRAPPER sqlite_fdw
OPTIONS (database '/tmp/test.db');
CREATE SERVER

cartodb_dev_user_b7861beb-21d4-46bc-ae00-5f09f77701a6_db=#
CREATE FOREIGN TABLE local_table(a int)
SERVER sqlite_server
OPTIONS (table 'test');
CREATE FOREIGN TABLE
```

test it works:

```
cartodb_dev_user_b7861beb-21d4-46bc-ae00-5f09f77701a6_db=# select * from local_table;
 a
----
 10
 10
 10
(3 rows)
```

CartoDB needs the database owner has all the permissions for ``publicuser`` select ones

```
-- only execute this next one if you want to give public access
cartodb_dev_user_b7861beb-21d4-46bc-ae00-5f09f77701a6_db=# grant select on local_table to publicuser;
GRANT
cartodb_dev_user_b7861beb-21d4-46bc-ae00-5f09f77701a6_db=# grant all on local_table to "development_cartodb_user_b7861beb-21d4-46bc-ae00-5f09f77701a6";
GRANT
```

Now you can use that table in any CartoDB Map including it in a sql query.

## problems

The main problem you will find is that after you update your data in your remote database the tiles are not updated. This is because the CartoDB cache system. It uses table names and a special trigger to know when a table is updated to invalidate caches but in case of remote tables this is not possible. In this case caching is not possible so we have to ways:

- Use CDB_TableMetadataTouch('local_table') everytime we need to invalidate cache for that table
- Add a function that hides the tables you are using. In case CartoDB does not know what tables are being used, cache headers are not set so the maps api always hit the database.

See https://github.com/CartoDB/Windshaft-cartodb/pull/297

