# CartoDB On-Premise FDW Guide

This guide shows how data from an external database can be rendered using the Maps API. SQLite is used in the example to simplify setup, but any database (or datasource) that is supported by an FDW for PostgreSQL could be used instead.

## Before Starting

In order to access the on-premise PostgreSQL you need to login in the internal CartoDB container. First login in the VM:
```
ssh ubuntu@onpremise_ip
# pass: ubuntu
```
Then, login in the container:
```
cartodb-ctl -c
```

## Setup the remote database

In a production situation, the remote database would already be running on a server somewhere in the customer's network. For this example, we will create a new SQLite database.
```
# sqlite3 /tmp/test.db
SQLite version 3.8.5 2014-08-15 22:37:57
Enter ".help" for usage hints.
sqlite> CREATE TABLE test (a int);
sqlite> insert into test values (10);
sqlite> insert into test values (10);
sqlite> insert into test values (10);
```

## Setup FDW in CartoDB

First you need to figure out what internal CartoDB database name has been assigned to your CartoDB user name. In order to know the database name you can do:
```
# psql \
    -U postgres \
    -d cartodb_production \
    -c "select database_name from users where username = 'YOURUSERNAME'";

                      database_name
----------------------------------------------------------
 cartodb_dev_user_b7861beb-21d4-46bc-ae00-5f09f77701a6_db
```
Then connect to the database:
```
# psql -U postgres cartodb_dev_user_b7861beb-21d4-46bc-ae00-5f09f77701a6_db
```
Now add FDW extension (this changes if you are not using sqlite) and create the FDW table. Each FDW documents the way the external table can be created

```sql
CREATE EXTENSION sqlite_fdw;

CREATE SERVER sqlite_server
    FOREIGN DATA WRAPPER sqlite_fdw
    OPTIONS (database '/tmp/test.db');

CREATE FOREIGN TABLE local_table
    (a int)
    SERVER sqlite_server
    OPTIONS (table 'test');
```
Then test that it works:
```sql
SELECT * FROM local_table;
```
In order to provide public access to an FDW table, you need to ensure that the ``publicuser`` has been granted the ``SELECT`` privilege to the foreign tables:
```sql
GRANT SELECT ON local_table TO publicuser;
GRANT ALL ON local_table TO development_cartodb_user_b7861beb-21d4-46bc-ae00-5f09f77701a6;
```
Now you can use that table in any CartoDB Map by including it in a SQL query.

## Potential Problems

The main problem you will find is that after you update your data in your remote database the tiles are not updated. This is because the CartoDB cache system uses table names and a special trigger to know when a table is updated to invalidate caches but in case of remote tables this is not possible. We can work around this in two ways:

- Manually invoke cache invalidation, using ``CDB_TableMetadataTouch('local_table')`` every time we need to invalidate cache for that table.
- Avoid the cache altogether, by adding a function that hides the tables you are using. When CartoDB does not know what tables are being used, cache headers are not set so the maps API always hits the database.

See also, https://github.com/CartoDB/Windshaft-cartodb/pull/297

# PostgreSQL FDW

The `postgres_fdw` extension in included with the PostgreSQL source code. Enter the `contrib` directory, `make` and `make install` and it is ready to go. Note the use of options to control what remote table the foreign table is mapped to, what columns are mapped to, and whether a foreign table is writeable or not.
```sql
CREATE EXTENSION postgres_fdw;

CREATE SERVER film_server 
    FOREIGN DATA WRAPPER postgres_fdw 
    OPTIONS (
        host 'localhost', 
        dbname 'foodb', 
        port '5432',
        use_remote_estimate 'false',
        updatable 'true'
);

CREATE USER MAPPING 
    FOR bob 
    SERVER film_server 
    OPTIONS (
        user 'bob', 
        password 'secret'
);

CREATE FOREIGN TABLE films (
    code        char(5) NOT NULL,
    title       varchar(40) OPTIONS ( column_name 'title_en' ) NOT NULL,
    did         integer NOT NULL,
    date_prod   date,
    kind        varchar(10),
    len         interval hour to minute
    )
    SERVER film_server
    OPTIONS (
        table_name 'films_en',
        schema_name 'webapps',
        use_postgis 'true', -- See below
        updatable 'false'
    );
```
## Spatial Enhancement

We have created a patched version of PostgreSQL that includes a `postgres_fdw` with support for PostGIS functions and operators. This version will pass spatial restrictions and functions to the remote database, making efficient mapping of remote spatial tables a possibility. 

* https://github.com/pramsey/postgres/tree/9.3-postgres-fdw-postgis
* https://github.com/pramsey/postgres/tree/9.4-postgres-fdw-postgis

Retrieve and build the appropriate branch for the version of PostgreSQL you want. Everything is exactly the same except there is an additional table option.

* `use_postgis`: When enabled on a foreign table will pass down any PostGIS operators or functions it receives for execution on the remote server. Naturally the remote server must have PostGIS enabled or this won't work at all.

# Oracle FDW

* http://laurenz.github.io/oracle_fdw/
* https://github.com/laurenz/oracle_fdw

Usage example:
```sql
CREATE EXTENSION oracle_fdw;

CREATE SERVER oradb 
    FOREIGN DATA WRAPPER oracle_fdw
    OPTIONS (
        dbserver '//dbserver.mydomain.com/ORADB'
    );

GRANT USAGE ON FOREIGN SERVER oradb TO development_cartodb_user_b7861beb-21d4-46bc-ae00-5f09f77701a6;

-- Then you can connect to PostgreSQL as 
-- "development_cartodb_user_b7861beb-21d4-46bc-ae00-5f09f77701a6":

CREATE USER MAPPING FOR development_cartodb_user_b7861beb-21d4-46bc-ae00-5f09f77701a6 
    SERVER oradb
    OPTIONS (user 'myremoteuser', password 'mypwd');

CREATE FOREIGN TABLE oratab (
          id        integer OPTIONS (key 'true')  NOT NULL, -- "key" option flags primary key
          text      character varying(30),
          start_time    timestamp,
          floating  double precision  NOT NULL
       ) 
    SERVER oradb 
    OPTIONS (
        schema 'MYREMOTEUSER', 
        table 'ORATAB'
     );
```

## Surprises

* Oracle has two time types: `timestamp` and `date`. Timestamps are accurate to fractions of second; dates are accurate to seconds. This is **different** from PostgreSQL, which uses timestamps that are very accurate and dates that are just calendar dates, to the nearest day.  If you have a `date` column in Oracle with an index on it, and you attempt to access it via the FDW, the index will not come into play, but the Oracle FDW maps **all** PostgreSQL time types into timestamps, not dates. To get dates through the FDW, you have to avoid the FDW type mapper, by using the `to_date()` function (this works because the FDW function mapper recognizes `to_date()` as a function it can pass through to Oracle untouched).

```sql
-- Don't use this
SELECT * FROM oratab WHERE timestamp < '2015-05-05 01:02:32';
-- Use this instead
SELECT * FROM oratab WHERE timestamp < to_date('2015-05-05 01:02:32', 'YYYY-MM-DD HH24:MI:SS');
```

* Because the Oracle Instant Client comes with its own LDAP implementation, it will clash with OpenLDAP library if Postgres is configured to use LDAP. Check the `LDAP Libraries` section of the [README](https://github.com/laurenz/oracle_fdw) file.


## Spatial support

Oracle spatial data type (`SDO_GEOMETRY`) is supported, but the `geometry_columns` metadata view will catalog foreign tables as `SRID=0` no matter they are correctly set up at Oracle using their own SRID cataloging numbers or using EPSG table.

So querying the Oracle metadata table gives the correct information:

```
SQL> select table_name, srid from user_sdo_geom_metadata where table_name like 'POINTS';

TABLE_NAME			       SRID
-------------------------------- ----------
POINTS				       4326
```

But querying the catalog in the same way `geometry_column` view is configured gives a 0 value:

```
testoracle=# SELECT c.relname::character varying(256) AS f_table_name,
    postgis_typmod_srid(a.atttypmod) as srid  
FROM pg_class c,  pg_attribute a, pg_type t, pg_namespace n
WHERE t.typname = 'geometry'::name AND a.attisdropped = false AND a.atttypid = t.oid AND a.attrelid = c.oid AND c.relnamespace = n.oid AND (c.relkind = 'r'::"char" OR c.relkind = 'v'::"char" 
OR c.relkind = 'm'::"char" OR c.relkind = 'f'::"char") AND NOT pg_is_other_temp_schema(c.relnamespace) 
AND NOT (n.nspname = 'public'::name AND c.relname = 'raster_columns'::name) AND 
has_table_privilege(c.oid, 'SELECT'::text) and c.relname like 'orapoints';
 f_table_name | srid 
--------------+------
 orapoints    |    0
(1 row)
```

Although the format is supported, functions are not mapped to oracle so Postgres will end up doing a full select over the table in order to apply any function on the geometry column. So if for example we have a world borders table and we want to count the countries that intersect a bounding box we will have something like this:

```
database=# explain select name from world where geom && ST_MakeEnvelop(20,20,40,40,4326);

QUERY PLAN 
---------------------------------------------------------------------------------------------------------
 Foreign Scan on world  (cost=10000.00..10000.00 rows=1000 width=178)
   Filter: (geom && '0103000020E610000001000000050000000000000000003440000000000000344000000000000034400000000000004440000000000000444000000000000044400000000000004440000000000000344000000000000034400000000000003440'::geometry)
   Oracle query: SELECT /*9f30fa765ded1ad160dcd1b55f9e6032*/ "NAME", "GEOM" FROM "CDBTEST"."WORLD_BORDERS"
(3 rows)
```

on the other hand if we do the filter by a numeric column then the filter is well passed to Oracle:

```
database=# explain select name from world where pop2005 < 1e7;

QUERY PLAN                                                                 
---------------------------------------------------------------------------------------------------------
 Foreign Scan on world  (cost=10000.00..10000.00 rows=1000 width=178)
   Oracle query: SELECT /*c1f09bfc9f6402f6f945d6b9e8da1ff3*/ "NAME", "POP2005" FROM "CDBTEST"."WORLD_BORDERS" WHERE ("POP2005" < 10000000)
(2 rows)
```