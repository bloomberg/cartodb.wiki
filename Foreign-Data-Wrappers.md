## Privileges

By default only the superuser can create servers, unless "USAGE" privilege
is granted to someone else for the foreign data wrapper itself. Example:
```
 grant usage on foreign data wrapper postgres_fdw to '....'
```

Privileges may also be granted on individual foreign servers or finally to the individual foreign table.
More here: http://www.postgresql.org/docs/9.3/static/sql-grant.html


## Example usage of the postgres_fdw Foreign Data Wrapper

```
-- Create the server
create server mydb foreign data wrapper postgres_fdw 
options ( dbname 'hisdb', port '5493', host 'remote_ip', sslmode 'require' );

-- Create user mapping
create user mapping for current_user server mydb options
( user 'remote_username', password 'remote_password' );

-- Create the table
create foreign table fdw_mytable(a int) server mydb options ( table_name 'histable' );
```

NOTE: the postgres_fdw wrapper _forbids_ to connect to remote databases not requiring a password.

NOTE2: the connection to the remote host is retained once activated (on first select of the table) and only drops on session end.