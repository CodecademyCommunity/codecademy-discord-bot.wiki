# Table of Contents
- [Installing on macOS](#installing-on-macos)
- [Installing on Windows](#installing-on-windows)
- [Installing on Linux](#installing-on-linux)
- [Utilities](#utilities)

# Installing on macOS

## Download the `.dmg` file
Link here: [MySQL downloads](https://dev.mysql.com/downloads/mysql/)
Notes:
* Make sure to choose the right OS from the dropdown menu
* If it sends you to a page asking you to signup, look below for a small "No thanks, just start my download."

## Install
Click the `.dmg` file, follow the installer instructions. Do **NOT** forget the password you set for root. Once finished, you should be able to find a control panel for MySQL if you go to "System Preferences" (it's usually a new tile at the bottom)

## Configure
1. Make sure your MySQL instance is running. Go to System Preferences > MySQL and you should see a green dot for ACTIVE INSTANCE.
2. You need to alias the `mysql` and `mysqladmin` commands so you can use them in the terminal:
```
$ cd ~
$ nano .zshrc
```
3. Once you are inside the nano editor, copy and paste the following two lines:
```
alias mysql="/usr/local/mysql/bin/mysql"
alias mysqladmin="/usr/local/mysql/bin/mysqladmin"
```
4. To close nano, press control-X, answer yes to changes, and press enter to confirm file name
5. Now you can get into `mysql` and create a new database. First command will ask for your password. And don't forget to replace db_name with whatever name you want to give your database
```
$ mysql -u root -p
$ mysql> CREATE DATABASE db_name
```

## Add database details to your `.env` file
Remember that the `.env` file is where we keep all the passwords, tokens and other sensitive information. We included this file in `.gitignore` so you should have your own local copy and it will never be shared (you never should anyways).

Add the following entries to your `.env` file:
```
DB_USER=
DB_HOST=
DB_DATABASE=
DB_PASSWORD=
```
After each `=` add the corresponding information. Your `DB_USER` should be **root** unless you created a new one, `DB_HOST` is usually **localhost**, `DB_DATABASE` is the name you gave your database in the previous step, `DB_PASSWORD` is the password you set for **root** (again, unless you set a new user).
Also note, you don't need to encapsulate these in `" "` unless they have spaces!

## Change login for your database
Now you need to change the way you login to your database so it will work with our codebase.
1. Login to your dashboard, replacing db_name with the name you gave your db
```
$ mysql -u root -p db_name
```
2. Inside mysql, do the following replacing `password` with your password:
```
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
```

## Recreate the database locally
In order to make sure your local database has the same structure as the one the live bot uses, do the following:
1. Navigate to the folder with the repo
2. Run the following:
```
$ npm run db-recreate
```
3. Now let's make sure everything worked. Log back into your `mysql` dashboard and check the available tables:
```
mysql> SHOW TABLES;
```
You should see something similar to this:
```
+--------------------+
| Tables_in_db_name  |
+--------------------+
| infractions        |
| mod_log            |
| verifications      |
+--------------------+
```

Congratulations! You are now ready to start using your local database with the repo for testing purposes :+1:

---

# Installing on Windows

# Installing on Linux

1. Follow [this article](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04) to get set up.
2. Inside of the mysql shell, create a database with the command `CREATE DATABASE your_db_name`.  If you want to use a separate (non-root) user to access this database, follow the instructions in the above article to create a new user.
3. Change the password plugin used for authenticating the user you want to access the database:
    ```sql
     ALTER USER 'your_username'@'localhost' IDENTIFIED WITH mysql_native_password BY 'your_password';
    ```
4. Add the database details to your `.env` file (see [the instructions](#add-database-details-to-your-env-file) above)
5. [Recreate the database locally](#recreate-the-database-locally) and you are ready to go.  


# Utilities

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