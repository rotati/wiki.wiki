This wiki applies for Postgres 9.4 and later versions.
More reference here, [PostgreSQL 9.4.12 Documentation](https://www.postgresql.org/docs/9.4/static/app-pgdump.html).

# Without RDS (Development & Staging)
### Backup
* To backup & restore data to a fresh new database schema

```
pg_dump db_name > backup_filename.dump
```

* To backup & restore data to an existing database schema, we would like to backup only the data, not the data structure.

```
pg_dump db_name --column-inserts --data-only > backup_filename.dump
```

* In case we want to omit the prefixed schema, we might want to use `--inserts`.

```
pg_dump db_name --inserts --data-only > backup_filename.dump
```

* To backup & restore only a specific schema, we need to specify schema option the backup scenario.

```
pg_dump db_name -n schema_name > backup_filename.dump
```


### Restore
```
psql db_name < backup_filename.dump
```

# With RDS (Production)

* To backup & restore data from RDS, we need to specify host and port number options to both scenario (Backup & Restore). You will be prompted to confirm the password.

```
pg_dump db_name -h host_name -p port_number > backup_filename.dump
```

```
psql db_name -h host_name -p port_number < backup_filename.dump
```