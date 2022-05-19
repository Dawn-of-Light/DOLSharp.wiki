Now that the database is created, we need to fill it with content data. 
The public DB from Eve-of-Darkness github will be the golden source for that.

## On Windows 10

Go into the [Eve-of-Darkness/public-db](https://github.com/Eve-of-Darkness/db-public) github repo.

There's no release define for this repo, so you can download the latest image via the "code" button and "Download ZIP" :

[[/images/db-1.png]]

Extract this archive in a dedicated directory and go into the "public-db-master/src/scripts/config" folder.

Rename the file "config.template.xml" to "config.xml" : 

[[/images/db-2.png]]

Now go into "public-db-master/src/scripts/bin/windows" and launch the "concat.exe".

[[/images/db-3.png]]

Confirm all the warning messages : after a few seconds, the file "public-db.sql" should be created in this directory.

Open HeidiSQL and connect to your DOL database.

In the file menu, select "Execute an SQL file" and indicate the sql file "public-db-master/src/scripts/bin/windows/public-db.sql".

[[/images/db-4.png]]

After a few minutes, your database is populated with all the data for NPC, items, spells, etc which are used by the DOL server.


## On Linux 

To populate the database, you need first to go into the [Eve-of-Darkness/public-db](https://github.com/Eve-of-Darkness/db-public) github repo.

Check the [latest release](https://github.com/Eve-of-Darkness/db-public/releases) defined for this repo and download the file named "public-db.mysql.sql.7z"

Extract this archive in a dedicated directory : 
    7z x public-db.mysql.sql.7z

A file named "public-db.mysql.sql" should be created in this folder once the extraction is completed.

Populate the "dol" database with this file : 

    mysql -u root -p -b dol < ./public-db.mysql.sql

After a few minutes, your database is populated with all the data for NPC, items, spells, etc which are used by the DOL server :)


## On MacOS 


To populate the database, you need first to go into the [Eve-of-Darkness/public-db](https://github.com/Eve-of-Darkness/db-public) github repo.

Check the [latest release](https://github.com/Eve-of-Darkness/db-public/releases) defined for this repo and download the file named "public-db.mysql.sql.7z"

Extract this archive in a dedicated directory : 
    7z x public-db.mysql.sql.7z

A file named "public-db.mysql.sql" should be created in this folder once the extraction is completed.

Populate the "dol" database with this file : 

    mysql -u root -p -b dol < ./public-db.mysql.sql

After a few minutes, your database is populated with all the data for NPC, items, spells, etc which are used by the DOL server :)

