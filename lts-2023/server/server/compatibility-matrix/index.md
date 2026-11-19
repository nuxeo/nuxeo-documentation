---
"ft:title": "Compatibility Matrix"
"ft:originId": "nuxeo_nxdoc_2023_compatibility-matrix_index"
---
<!-- source: nxdoc\2023\compatibility-matrix\index.html -->

## Java

Supported Java version: **JDK 17** (Azul's Zulu OpenJDK or Oracle's JDK).

## Databases

The Nuxeo Platform supports the following databases.

- Recommended, validated by continuous integration:

    - MongoDB 6.0.2
    - PostgreSQL 13

- Supported, not validated by continuous integration:

    - MongoDB 4.0, 4.2, 4.4, 5.0, 7.0, 8.0 and 8.1
    - PostgreSQL 11 and 12
    - MariaDB 10.3
    - MySQL 8.0
    - Oracle 18c
    - SQL Server 2017


**Notes**

Nuxeo Platform will likely work with greater versions of the aforementioned databases. Do not hesitate to inform Nuxeo support of your attempts with different versions. More information can be found on the [Database Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_database-configuration_index) page.<br> Note that Nuxeo Server is shipped with an embedded H2 database, for quick evaluation purposes. One of the listed databases is required for a production set up or for a more thorough evaluation, like performance testing.

## Application Servers

Nuxeo Platform can be based on [Tomcat](http://tomcat.apache.org/). The supported version is:

- Tomcat 9.0.x

Nuxeo is shipped with an embedded Tomcat server.

## OpenSearch

Nuxeo Platform is tested against an OpenSearch cluster 1.3.6 using OpenSearch Java libraries 1.3.11.

More information can be found on the [OpenSearch Setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_search-setup_index) page.

## Elasticsearch

Nuxeo Platform is tested against 2 Elasticsearch clusters using OpenSearch Java libraries 1.3.11:

- an 7.17.9 Elasticsearch cluster
- an 8.7.0 Elasticsearch cluster

More information can be found on the [Elasticsearch Setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_search-setup_index) page.

## Kafka

Nuxeo Platform is tested against a Kafka cluster 3.6.x deployed in KRaft mode. Nuxeo uses Kafka Java libraries 3.9.x.

Kafka supports backward and forward compatibility, though we advise to use the latest available stable version.

!!! Caution
    Since Kafka 3.6, it’s possible to deploy Kafka without Zookeeper using KRaft mode. This requires at least Nuxeo LTS 2023.33.


## Browsers

Depending on the user interface addon or applications you use, the browser requirements can differ. See the relevant pages:

- [Nuxeo JSF UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-jsf-ui_index)
- [Nuxeo Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_web-ui-overview_index)
