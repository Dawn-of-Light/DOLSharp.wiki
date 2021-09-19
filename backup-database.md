It's important to backup on a regular basis your MariaDB database.

## On Windows10

## On Linux

You can use the "mysqldump" command for that : 

mysqldump --user=root --password=mypass --lock-tables --databases dol >/data/backup/dol_backup.sql

If you need to restore the DB, you just need to use the corresponding backup file : 

mysql -u root -p -b dol </data/backup/dol_backup.sql

