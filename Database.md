Dawn of Light Server Support two Database Backend:
+ MySQL
+ SQLite

The Database implementation rely mostly on Insert/Update/Select/Delete statements for runtime
Database Schema Initialization and Upgrade need Create Table/Alter Table/Create Indexes/Drop Indexes/Create Unique Constraint/Drop Unique Constraints statements, SQLite is unable to handle Alter Table statements it won't support Automatic Schema Upgrade

### MySQL

MySQL is the full featured Database Backend, it can work with either MySQL or MariaDB and support automatic schema upgrade.

### SQLite

SQLite is the failsafe Backend, allowing to use DOL Server with no configuration and no third party Database, but it won't support schema upgrade, only Initialization.