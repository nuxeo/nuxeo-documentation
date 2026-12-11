---
"ft:title": "Connecting Nuxeo to the Database"
"ft:originId": "nuxeo_nxdoc_connecting-nuxeo-to-the-database_index"
---
<!-- source: nxdoc\connecting-nuxeo-to-the-database\index.html -->

To connect Nuxeo to a database, you need to:

1. Enable this database in Nuxeo.
2. Configure the database connection parameters.

## Enabling Database in Nuxeo

First of all, please make sure you've read the documentation about [Configuration Templates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_configuration-templates_index).

By default, the `default` template is enabled on your Nuxeo server. This is the default Nuxeo configuration using an embedded H2 database. It is designed for development or test purpose. **Do not** use this in production or for performance evaluations.

Depending on the database you want to enable, you need to either:

- Set the related template in the `nuxeo.conf` file. This is the case for:

    - MongoDB
    - PostgreSQL

- Install the related package. This is the case for:

    - MySQL
    - MariaDB
    - Oracle
    - Microsoft SQL Server


### MongoDB

To enable the MongoDB database, in the `nuxeo.conf` file, uncomment or edit the `nuxeo.templates` parameter and replace `default` with `mongodb`.

When using the `mongodb` template, the MongoDB Java drivers are included in the Nuxeo server. They are located in the `$NUXEO_HOME/lib/` directory. However, if needed, you can use another version from the [MongoDB Java Drivers](https://www.mongodb.com/docs/drivers/java-drivers/) site.

!!! Tip
    You can use a later driver with an earlier database version, see the [MongoDB Compatibility](https://www.mongodb.com/docs/drivers/java/sync/current/compatibility/#compatibility-table-legend) documentation.


See the page [MongoDB](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_mongodb_index) for more information on the database configuration.

### PostgreSQL

To enable the PostgreSQL database, in the `nuxeo.conf` file, uncomment or edit the `nuxeo.templates` parameter and replace `default` with `postgresql`.

When using the `postgresql` template, the PostgreSQL JDBC driver is included in the Nuxeo server. It is located in the `$NUXEO_HOME/lib/` directory. However, if needed, you can use another version from the [PostgreSQL JDBC Driver](https://jdbc.postgresql.org/) site.

!!! Tip
    You can use a later driver with an earlier database version, for instance the 42.7 driver still works with PostgreSQL 8.2 and higher.


See the page [PostgreSQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_postgresql_index) for more information on the database configuration.

### MySQL

To enable the MySQL database, install the [nuxeo-mysql-package](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-mysql-package) package. This adds the `mysql` template to the `nuxeo.templates` parameter in the `nuxeo.conf` file.

When installing the `nuxeo-mysql-package` package, the MySQL JDBC driver is **not** included in the Nuxeo server. This is for legal reasons. To install it, download the appropriate driver from the [MySQL Community Downloads](https://dev.mysql.com/downloads/connector/j/) site and place it in the `$NUXEO_HOME/lib/` directory.

We recommend using a near-infinite [wait_timeout](http://dev.mysql.com/doc/refman/5.5/en/server-system-variables.html#sysvar_wait_timeout) in the MySQL server configuration. See the page [MySQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_mysql_index) for more information on the database configuration.

### MariaDB

To enable the MariaDB database, install the [nuxeo-mariadb-package](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-mariadb-package) package. This adds the `mariadb` template to the `nuxeo.templates` parameter in the `nuxeo.conf` file.

When installing the `nuxeo-mariadb-package` package, the MariaDB JDBC driver is included in the Nuxeo server. It is located in the `$NUXEO_HOME/lib/` directory. However, if needed, you can use another version from the [MariaDB Connector/J](https://mariadb.com/kb/en/about-mariadb-connector-j/) site.

See the page [MariaDB](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_mariadb_index) for more information on the database configuration.

### Oracle

To enable the Oracle database, install the [nuxeo-oracle-package](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-oracle-package) package. This adds the `oracle` template to the `nuxeo.templates` parameter in the `nuxeo.conf` file.

When installing the `nuxeo-oracle-package` package, the Oracle JDBC driver is **not** included in the Nuxeo server. This is for legal reasons. To install it, download the appropriate driver from the [Oracle Database JDBC driver and Companion Jars Downloads](https://www.oracle.com/database/technologies/appdev/jdbc-downloads.html) site and place it in the `$NUXEO_HOME/lib/` directory.

See the page [Oracle](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_oracle_index) for more information on the database configuration.

### Microsoft SQL Server

To enable the Microsoft SQL Server database, install the [nuxeo-mssql-package](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-mssql-package) package. This adds the `mssql` template to the `nuxeo.templates` parameter in the `nuxeo.conf` file.

When installing the `nuxeo-mssql-package` package, the Microsoft SQL Server JDBC Driver is included in the Nuxeo server. It is located in the `$NUXEO_HOME/lib/` directory. However, if needed, you can use another version from the [Microsoft JDBC Driver for SQL Server](https://learn.microsoft.com/en-us/sql/connect/jdbc/microsoft-jdbc-driver-for-sql-server) site.

See the page [Microsoft SQL Server](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_microsoft-sql-server_index) for more information on the database configuration.

## Configuring Database Connection Parameters

In the `nuxeo.conf` file, depending on your Database choice, you have to uncomment or edit the parameters below and provide their values:

### MongoDB Database (Recommended)

- `nuxeo.mongodb.server`
- `nuxeo.mongodb.dbname`

### SQL Database

- `nuxeo.db.name`
- `nuxeo.db.user`
- `nuxeo.db.password`
- `nuxeo.db.host`
- `nuxeo.db.port`

!!! Tip
    **For production or load testing environments:** These are the minimum required parameters to enable the Nuxeo server to communicate with the database. For a production or load testing environment, you may need to provide the other commented parameters.


**Related Admin Documentation**

- [How to Estimate Volume Usage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-estimate-volume-usage_index)
- [MySQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_mysql_index)
- [Microsoft SQL Server](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_microsoft-sql-server_index)
- [Oracle](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_oracle_index)
- [PostgreSQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_postgresql_index)
