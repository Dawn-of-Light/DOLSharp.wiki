Now that the database is created, we need to fill it with content data. 
The public DB from Eve-of-Darkness github will be the golden source for that.

## ![win](https://github.com/Dawn-of-Light/DOLSharp/assets/57635141/8eef216c-58da-4524-ae7d-f510c66e2cbf) On Windows 10

Go into the [Eve-of-Darkness/public-db](https://github.com/Eve-of-Darkness/db-public) github repo.

Check the [latest release](https://github.com/Eve-of-Darkness/db-public/releases) defined for this repo and download the file named "public-db.mysql.sql.7z"

Extract this archive in a dedicated directory.

A file named "public-db.mysql.sql" should be created in this folder once the extraction is completed.

Open HeidiSQL and connect to your DOL database.

In the file menu, select "Execute an SQL file" and indicate the sql file "public-db.mysql.sql".

![db-4](https://github.com/Dawn-of-Light/DOLSharp/assets/57635141/fbb24846-9822-44bf-b5b5-e229a98f8207)

> [!NOTE]
> After a few minutes, your database is populated with all the data for NPC, items, spells, etc which are used by the DOL server.


## ![debian](https://github.com/Dawn-of-Light/DOLSharp/assets/57635141/fefc514d-e1c4-4c33-9705-53e5bb354b8f) On Linux 

To populate the database, you need first to go into the [Eve-of-Darkness/public-db](https://github.com/Eve-of-Darkness/db-public) github repo.

Check the [latest release](https://github.com/Eve-of-Darkness/db-public/releases) defined for this repo and download the file named "public-db.mysql.sql.7z"

Extract this archive in a dedicated directory : 
    7z x public-db.mysql.sql.7z

A file named "public-db.mysql.sql" should be created in this folder once the extraction is completed.

Populate the "dol" database with this file : 

    mysql -u root -p -b dol < ./public-db.mysql.sql

> [!NOTE]
> After a few minutes, your database is populated with all the data for NPC, items, spells, etc which are used by the DOL server.



## ![macos](https://github.com/Dawn-of-Light/DOLSharp/assets/57635141/6303a6dc-2125-493e-8610-cf3af4636c5e) On MacOS 


To populate the database, you need first to go into the [Eve-of-Darkness/public-db](https://github.com/Eve-of-Darkness/db-public) github repo.

Check the [latest release](https://github.com/Eve-of-Darkness/db-public/releases) defined for this repo and download the file named "public-db.mysql.sql.7z"

Extract this archive in a dedicated directory : 
    7z x public-db.mysql.sql.7z

A file named "public-db.mysql.sql" should be created in this folder once the extraction is completed.

Populate the "dol" database with this file : 

    sudo mysql -u root -p -b dol < ./public-db.mysql.sql

> [!NOTE]
> After a few minutes, your database is populated with all the data for NPC, items, spells, etc which are used by the DOL server.

