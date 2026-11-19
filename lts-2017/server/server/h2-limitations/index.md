---
"ft:title": "H2 Limitations"
"ft:originId": "nuxeo_nxdoc_910_h2-limitations_index"
---
<!-- source: nxdoc\910\h2-limitations\index.html -->

H2 is first and foremost designed to be an embedded database. We use it in Nuxeo to provide an easy-to-use downloadable demo platform, but it should **never** be used in production.

H2 limitations:

- It has very bad concurrent behavior (writing a row locks the whole table, therefore deadlocks are much more frequent).
- Its full-text embedding (using Apache Lucene) is not really transactional.
- It has a poor query optimizer.

**Related Documentation**

- [PostgreSQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_postgresql_index)
- [Oracle](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_oracle_index)
- [MySQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_mysql_index)
- [Microsoft SQL Server](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_microsoft-sql-server_index)
