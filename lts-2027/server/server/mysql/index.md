---
"ft:title": "MySQL"
"ft:originId": "nuxeo_nxdoc_mysql_index"
---
<!-- source: nxdoc\mysql\index.html -->

The Nuxeo Platform supports the following MySQL version:

MySQL 8.0

## Configuration

To configure Nuxeo to connect to a MySQL database:

1. Install the [nuxeo-mysql-package](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-mysql-package) package. This package:

    - Enables the `mysql` template in the `nuxeo.conf` file.
    - Does **not** include the MySQL JDBC driver, see the JDBC Driver section below.

2. [Configure the database connection](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_connecting-nuxeo-to-the-database_index) from the nuxeo.conf file.

### Grants

Since Nuxeo 8.1, Nuxeo needs access to the `information_schema.routines` table to be able to determine if stored procedures need to be upgraded. All users have read access to this table, but Nuxeo needs to be able to write the stored procedures:

```
SET GLOBAL log_bin_trust_function_creators = 1;
```

### Connections

Because MySQL by default likes to drop connections after a short idle time, if you don't use a datasource pool configuration that always checks for valid connections Nuxeo Platform may unexpectedly use a closed connection and this can cause various errors.

Therefore we strongly suggest that you configure MySQL to never drop idle connections, by using a huge value for [wait_timeout](http://dev.mysql.com/doc/refman/5.5/en/server-system-variables.html#sysvar_wait_timeout).

## JDBC Driver

The Nuxeo Platform needs the MySQL JDBC driver (MySQL Connector/J) to establish a connection to the database. For legal reasons, it is not included in the `nuxeo-mysql-package` package.

The driver can be downloaded from the [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/) download site, or from Maven Central (`com.mysql:mysql-connector-j`).

The driver must be in the `$NUXEO_HOME/lib` directory. If you are using the `mysql` template (`nuxeo.templates=mysql` in `nuxeo.conf`), just put the driver in the `$NUXEO_HOME/templates/mysql/lib` directory.

!!! Tip
    With the Nuxeo Docker image, copy the driver after installing the package, for instance: `COPY --chown=900:0 mysql-connector-j-<version>.jar /opt/nuxeo/server/lib/`.

## Recent versions

MySQL 5.6 and MySQL 5.7 compatibility needs an update in the ROW_FORMAT used for the tables that my have large row sizes (see [this](http://dev.mysql.com/doc/refman/5.6/en/innodb-row-format-dynamic.html) for more). This is not yet automatically done by Nuxeo.

## Limitations

If you choose MySQL for your Nuxeo project, you should know that in the past, we have encountered some limitations that could impact your user experience.

### Limitations That Impact Functionality

- Prior to MySQL 5.6.4, MySQL did not have a datetime data type with a precision less than 1 second ([reference](http://dev.mysql.com/doc/refman/5.6/en/fractional-seconds.html)). Nuxeo now makes use of this high-resolution data type but this wasn't possible before.
- Prior to MySQL 5.6, configuration of fulltext features required external plugins to change things like stop words or stemming rules ([reference](http://dev.mysql.com/doc/refman/5.5/en/fulltext-stopwords.html)). Since MySQL 5.6 this is not a problem anymore ([reference](http://dev.mysql.com/doc/refman/5.6/en/fulltext-stopwords.html)).
- It is not possible to get proper relevance ranking for boolean full-text results, or to normalize the relevance between 0 and 1. This can lead to imprecise fulltext results.
- MySQL has a 64 KB row size limit, which means that it is not possible to put more than a few long `VARCHAR()` columns in a table or a schema. This means any custom schemas created for Nuxeo have to be carefully defined to not contain too many string fields. **Note:** MySQL is not alone in having row size limitations, and it is possible to use a `TEXT`/`CLOB` column to work around the size limit by specifying the field as `<field type="largetext">`; see [NXP-3993](http://jira.nuxeo.com/browse/NXP-3993).)
- In MySQL, equality tests for strings are case-insensitive. This means that some custom application queries may confuse uppercase and lowercase.

### Limitations That Impact Performance

- The lack of array datatypes in the stored procedures language prevented us from implementing optimizations related to descendants/ancestors checks and to security checks. This means that large data sets will have problems deleting documents and doing security checks efficiently.
- Triggers are not activated by cascaded foreign key actions ([reference](http://dev.mysql.com/doc/refman/5.5/en/innodb-foreign-key-constraints.html)).
- Foreign key on delete cascade operations are limited to 15 levels deep, which means that recursive deletion of folders that deep cannot be done by the database alone ([reference](http://dev.mysql.com/doc/refman/5.5/en/innodb-foreign-key-constraints.html)).
- Full-text operations have concurrent behavior problems when there are writes due to MyISAM locking issues. This means that concurrent updates to different documents may end up causing user-visible errors. At this time, the locking impact is unknown for MySQL 5.6 and InnoDB fulltext tables.

### Other Limitations

- MySQL loses connections unexpectedly, which requires configuring `;autoReconnect=true` as a workaround, which could cause transaction problems. (It's better to configure MySQL with an near-infinite [wait_timeout](http://dev.mysql.com/doc/refman/5.5/en/server-system-variables.html#sysvar_wait_timeout)).
- Prior to MySQL 5.6, full-text support was not transactional as full-text required MyISAM tables ([reference](http://dev.mysql.com/doc/refman/5.5/en/fulltext-search.html)). Since MySQL 5.6 this is not a problem anymore, as InnoDB tables can be used ([reference](http://dev.mysql.com/doc/refman/5.6/en/fulltext-search.html)). See the InnoDB Full-text Search in MySQL 5.6 articles: [part 1](http://www.mysqlperformanceblog.com/2013/02/26/myisam-vs-innodb-full-text-search-in-mysql-5-6-part-1/), [part 2](http://www.mysqlperformanceblog.com/2013/03/04/innodb-full-text-search-in-mysql-5-6-part-2-the-queries/), [part 3](http://www.mysqlperformanceblog.com/2013/07/31/innodb-full-text-search-in-mysql-5-6-part-3/).

**Related topics**

- [Connecting Nuxeo to the Database](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_connecting-nuxeo-to-the-database_index)
- [How to Estimate Volume Usage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-estimate-volume-usage_index)
