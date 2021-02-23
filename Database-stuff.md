## Wipe and recreate

You can wipe the MySQL database and re-create all tables from scratch.
To use this new script, run the following command:

```
$ npm run db-recreate
```

> :warning: You need a few things to run your DB locally:
>
> * You need to have `DB_USER`, `DB_HOST`, `DB_DATABASE` and `DB_PASSWORD` for a MySQL db in your `.env` file
> * Your DB User must have perms to drop and create tables