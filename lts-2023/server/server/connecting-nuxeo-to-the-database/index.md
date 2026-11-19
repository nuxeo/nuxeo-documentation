---
"ft:title": "Connecting Nuxeo to the Database"
"ft:originId": "nuxeo_nxdoc_2023_connecting-nuxeo-to-the-database_index"
---
<!-- source: nxdoc\2023\connecting-nuxeo-to-the-database\index.html -->

To connect Nuxeo to your database, you need to tell Nuxeo which database template to use and provide the database connection information.

## Connecting Nuxeo to the Database From the nuxeo.conf File

By default, the "default" template is enabled on your Nuxeo server (see the Database templates section for more information on this template). You need to edit it to change the template to be used.

1. Open your `nuxeo.conf` file with a text editor.

    !!! Caution
        **For Windows users:** Do not use Office writers, nor Notepad. Wordpad is fine, Notepad++ and SciTE are good text editors, there are a lot of [other text editors](https://en.wikipedia.org/wiki/List_of_text_editors).


2. If needed, uncomment or edit the `nuxeo.templates` parameter and replace `default` with the wanted database template's name (see Database Templates section).
3. Depending on your Database choice, you have to uncomment or edit the parameters below and provide their values:

    1. SQL Database:

        - `nuxeo.db.name`
        - `nuxeo.db.user`
        - `nuxeo.db.password`
        - `nuxeo.db.host`
        - `nuxeo.db.port`

    2. MongoDB Database:

        - `nuxeo.mongodb.server`
        - `nuxeo.mongodb.dbname`

4. Save your modifications.
5. Restart the server.

!!! Tip
    **For production or load testing environments:** These are the minimum required parameters to enable the Nuxeo server to communicate with the database. For a production or load testing environment, you may need to provide the other commented parameters.


## Database Templates

The default available database templates are:

- `common`: Common template used by other templates
- `custom`: Sample custom templates. Of course, this template is empty by default. One should copy it outside `$NUXEO_HOME` and adapt to their needs. See related section below.
- [`default`](https://doc.nuxeo.com/nxdoc/2023/connecting-nuxeo-to-the-database/): default Nuxeo configuration template for test purpose
- `docker`: Template to be used in the [Docker image](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_docker-image_index) to only append the server logs to the console, not to a `server.log` file. Also, see the page about [Logs](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_logs_index).
- `docker-json`: Same as the `docker` template but allows to append the console logs as JSON.
- [`https`](https://doc.nuxeo.com/nxdoc/2023/http-and-https-reverse-proxy-configuration/): (not recommended) Template to make the server listen to port 443 (HTTPS)
- [`mariadb`](https://doc.nuxeo.com/nxdoc/2023/mariadb/): MariaDB configuration template (since Nuxeo FT 9.1; for older versions of Nuxeo the `mysql` template should be used)
- `mariadb-quartz-cluster`
- [`mongodb`](https://doc.nuxeo.com/nxdoc/2023/mongodb/): MongoDB configuration template
- [`mssql`](https://doc.nuxeo.com/nxdoc/2023/microsoft-sql-server/): MS SQL Server configuration template
- `mssql-quartz-cluster`
- [`mysql`](https://doc.nuxeo.com/nxdoc/2023/mysql/): MySQL configuration template
- `mysql-quartz-cluster`
- [`oracle`](https://doc.nuxeo.com/nxdoc/2023/oracle/): Oracle configuration template
- `oracle-quartz-cluster`;
- [`postgresql`](https://doc.nuxeo.com/nxdoc/2023/postgresql/): PostgreSQL configuration template
- `postgresql-quartz-cluster`

The most commonly used templates are described below. For more information read the page [Configuration Templates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_configuration-templates_index).

### Default

This is the default Nuxeo configuration using an embedded H2 database. It is designed for development or test purpose. **Do not** use this in production or for performance evaluations.

- Repository backend: H2
- Services backend: H2

### PostgreSQL (Recommended)

This is the recommended configuration for production, based on PostgreSQL.

- Repository backend: PostgreSQL XA
- Services backend: PostgreSQL XA

The PostgreSQL driver is included in the Nuxeo applications by default. However, if needed you can download a more recent version from [http://jdbc.postgresql.org/download.html#current](http://jdbc.postgresql.org/download.html#current).

The JAR (for instance `postgresql-9.4-1212.jar`) is located in `$NUXEO/lib/`.

!!! Tip
    You can use a later driver with an earlier database version, for instance the 9.4 driver still works with PostgreSQL 9.2 or 9.3.


See the page [PostgreSQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_postgresql_index) for more information on the database configuration.

### Oracle

- Repository backend: Oracle XA
- Services backend: Oracle XA

The driver is not included in Nuxeo applications for legal reasons. To install it:

1. Download the appropriate JDBC driver from [http://www.oracle.com/technetwork/database/features/jdbc/index-091264.html](http://www.oracle.com/technetwork/database/features/jdbc/index-091264.html).
2. The JAR (`ojdbc7.jar`) must be placed in `$NUXEO/lib/`.

See the page [Oracle](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_oracle_index) for more information on the database configuration.

### Microsoft SQL Server

- Repository backend: Microsoft SQL Server XA
- Services backend: Microsoft SQL Server XA

The Microsoft JDBC driver is already shipped with Nuxeo.

The JAR (for instance `sqljdbc-4.2.6420.jar`) is located in `$NUXEO/lib/`.

See the page [Microsoft SQL Server](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_microsoft-sql-server_index) for more information on the database configuration.

### MySQL

- Repository backend: MySQL XA
- Services backend: MySQL XA

The JDBC driver (dowloadable from [http://www.mysql.com/downloads/connector/j/](http://www.mysql.com/downloads/connector/j/)) is included in Nuxeo applications and is located in `$NUXEO/lib/`.

We recommend using a near-infinite [wait_timeout](http://dev.mysql.com/doc/refman/5.5/en/server-system-variables.html#sysvar_wait_timeout) in the MySQL server configuration. See the page [MySQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_mysql_index) for more information on the database configuration.

## Connecting Nuxeo to the Database From the JSF Admin Center

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


1. In the Admin Center, click on the **Setup** tab of system information section.
2. In the **Main information** section, select the target database in the drop down menu. A new **Database Information** section is displayed on the page.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/connecting-nuxeo-to-the-database/AdminCenter-database.png" alt="image" width="500"> -->

3. Fill in the database connection information.
4. Click on the **Save** button displayed below the Email information section.
5. Restart your server.

**Related Admin Documentation**

- [How to Estimate Volume Usage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-estimate-volume-usage_index)
- [MySQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_mysql_index)
- [Microsoft SQL Server](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_microsoft-sql-server_index)
- [Oracle](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_oracle_index)
- [PostgreSQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_postgresql_index)
