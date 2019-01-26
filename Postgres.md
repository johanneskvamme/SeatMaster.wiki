How to set up psql database.
```bash
$ psql -U postgres
```
```sql
CREATE DATABASE bachelor;
\c bachelor;
CREATE ROLE bachelor_usr;
GRANT ALL PRIVILEGES ON DATABASE bachelor TO bachelor_usr;
ALTER ROLE bachelor_usr PASSWORD '';
ALTER ROLE bachelor_usr WITH LOGIN:
```