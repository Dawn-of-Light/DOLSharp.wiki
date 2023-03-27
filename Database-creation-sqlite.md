The data storage for the DOL server requires a database : the one which will be created here is via Sqlite.

## On Windows 10 

The first step is install Sqlite tool on your system.

Then upload the database content from Eve-of-Darkness GitHub and execute the SQL file : 

sqlite3.exe dol.sqlite3.db ".read public-db.sqlite.sql"

## On MacOS or Linux

The first step is install Sqlite tool on your system.

Then to populate the database, you need first to go into the [Eve-of-Darkness/public-db](https://github.com/Eve-of-Darkness/db-public) github repo.

Check the [latest release](https://github.com/Eve-of-Darkness/db-public/releases) defined for this repo and download the file named "public-db.mysql.sql.7z"

Extract this archive in a dedicated directory : 
    7z x public-db.mysql.sql.7z

A file named "public-db.mysql.sql" should be created in this folder once the extraction is completed.

Populate the "dol" database with this file : 

    cat public-db.sqlite.sql | sqlite3 dol.sqlite3.db

After a few minutes, your database is populated with all the data for NPC, items, spells, etc which are used by the DOL server :)


