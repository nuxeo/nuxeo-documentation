---
"ft:title": "Compatibility Matrix"
"ft:originId": "nuxeo_nxdoc_compatibility-matrix_index"
---
<!-- source: nxdoc\compatibility-matrix\index.html -->

## Java

Supported Java version: **JDK 21** (Azul's Zulu OpenJDK or Oracle's JDK).

## Databases

The Nuxeo Platform supports the following databases.

- Recommended, validated by continuous integration:

    - MongoDB 8 / MongoDB Atlas
    - PostgreSQL 16

- Supported, not validated by continuous integration:

    - MongoDB greater than 4.2
    - PostgreSQL greater than 11
    - MariaDB 10.3
    - MySQL 8.0
    - Oracle 18c
    - SQL Server 2022


**Notes**

Nuxeo Platform will likely work with greater versions of the aforementioned databases. Do not hesitate to inform Nuxeo support of your attempts with different versions. More information can be found on the [Database Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_database-configuration_index) page.<br> Note that Nuxeo Server is shipped with an embedded H2 database, for quick evaluation purposes. One of the listed databases is required for a production set up or for a more thorough evaluation, like performance testing.

## Application Servers

Nuxeo Platform can be based on [Tomcat](http://tomcat.apache.org/). The supported version is:

- Tomcat 10.1.x

Nuxeo is shipped with an embedded Tomcat server.

## OpenSearch

Nuxeo Platform supports OpenSearch1, Opensearch2 and OpenSearch3 clusters.

Nuxeo Platform is fully tested against an OpenSearch1 cluster, using OpenSearch Java libraries 1.3.

Nuxeo Platform is partially tested against OpenSearch1, OpenSearch2 and OpenSearch3 clusters using OpenSearch Java libraries 2.x.

The compatibility matrix for the packages is provided below:

```
nuxeo-search-client-opensearch1: OS1 ✅, OS2 🚫, OS3 🚫, ES7 ✅, ES8 ✅, ES9 🚫, embed ✅
nuxeo-audit-opensearch1:         OS1 ✅, OS2 🚫, OS3 🚫, ES7 ✅, ES8 ✅, ES9 🚫, embed ✅
nuxeo-search-client-opensearch2: OS1 ✅, OS2 ✅, OS3 ✅, ES7 ✅, ES8 🚫, ES9 🚫, embed ✅
nuxeo-audit-opensearch2:         OS1 ✅, OS2 ✅, OS3 ✅, ES7 ✅, ES8 🚫, ES9 🚫, embed ✅
```

More information can be found on the [Search setup for OpenSearch 1.x and Elasticsearch 7.x–8.x](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-opensearch1_index) and [Search setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup_index) pages.

## Elasticsearch

Nuxeo Platform supports Elastisearch7, Elasticsearch8 and Elasticsearch9 clusters.

Nuxeo Platform is fully tested against Elasticsearch7 and Elasticsearch8 clusters using OpenSearch Java libraries 1.3.

Nuxeo Platform is partially tested against Elasticsearch9 cluster using Elasticsearch Java libraries 9.x.

The compatibility matrix for the packages is provided below:

```
nuxeo-search-client-opensearch1:    OS1 ✅, OS2 🚫, OS3 🚫, ES7 ✅, ES8 ✅, ES9 🚫, embed ✅
nuxeo-audit-opensearch1:            OS1 ✅, OS2 🚫, OS3 🚫, ES7 ✅, ES8 ✅, ES9 🚫, embed ✅
nuxeo-search-client-elasticsearch9: OS1 🚫, OS2 🚫, OS3 🚫, ES7 🚫, ES8 🚫, ES9 ✅, embed 🚫
nuxeo-audit-elasticsearch9:         OS1 🚫, OS2 🚫, OS3 🚫, ES7 🚫, ES8 🚫, ES9 ✅, embed 🚫
```

More information can be found on the [Search setup for OpenSearch 1.x and Elasticsearch 7.x–8.x](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-opensearch1_index) (Elasticsearch 7–8 via `nuxeo-search-client-opensearch1`), [Search setup for Elasticsearch 9.x](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-elasticsearch9_index), and [Search setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup_index) pages.

## MongoDB Atlas Search

When the repository runs on MongoDB Atlas, Nuxeo Platform can use MongoDB Atlas Search as its search backend instead of an external OpenSearch or Elasticsearch cluster, using the `nuxeo-search-client-mongoatlas` package.

More information can be found on the [MongoDB Atlas Search](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-setup-mongoatlas_index) page.

## Kafka

Nuxeo Platform is tested against a Kafka cluster 3.9.x deployed in KRaft mode. Nuxeo uses Kafka Java libraries 3.9.x.

Kafka supports backward and forward compatibility, though we advise to use the latest available stable version.

!!! Caution
    Since Kafka 3.6, it’s possible to deploy Kafka without Zookeeper using KRaft mode. This requires at least Nuxeo LTS 2025.5.


## Browsers

Depending on the user interface addon or applications you use, the browser requirements can differ. See the relevant pages:

- [Nuxeo Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-overview_index)
