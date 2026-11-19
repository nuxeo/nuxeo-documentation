---
"ft:title": "Compatibility Matrix"
"ft:originId": "nuxeo_nxdoc_2021_compatibility-matrix_index"
---
<!-- source: nxdoc\2021\compatibility-matrix\index.html -->

## Java

Supported Java version: **JDK 11** (Azul's Zulu OpenJDK or Oracle's JDK).

## Databases

The Nuxeo Platform supports the following databases.

- Recommended, validated by continuous integration:

    - MongoDB 4.4
    - PostgreSQL 13

- Supported, not validated by continuous integration:

    - MongoDB 4.0, 4.2, 4.4, 5.0 and 6.0
    - PostgreSQL 11 and 12
    - MariaDB 10.3
    - MySQL 8.0
    - Oracle 18c
    - SQL Server 2017


**Notes**

Nuxeo Platform will likely work with greater versions of the aforementioned databases. Do not hesitate to inform Nuxeo support of your attempts with different versions. More information can be found on the [Database Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_database-configuration_index) page.<br> Note that Nuxeo Server is shipped with an embedded H2 database, for quick evaluation purposes. One of the listed databases is required for a production set up or for a more thorough evaluation, like performance testing.

## Application Servers

Nuxeo Platform can be based on [Tomcat](http://tomcat.apache.org/). The supported version is:

- Tomcat 9.0.x

Nuxeo is shipped with an embedded Tomcat server.

## Redis

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Nuxeo Platform Version:</th>
<th>LTS 2021</th>
<th>LTS 2019</th>
<th>LTS 2017</th>
<th>LTS 2016</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Redis</strong></td>
<td>2.8.x <br> 3.0.x <br> 3.2.x <br> 4.0.x <br> 5.0.x <br> 6.0.x</td>
<td>2.8.x <br> 3.0.x <br> 3.2.x <br> 4.0.x</td>
<td>2.8.x <br> 3.0.x <br> 3.2.x <br> 4.0.x</td>
<td>2.8.x <br> 3.0.x <br> 3.2.x <br> 4.0.x</td>
</tr>
</tbody>
</table>

More information can be found on the [Nuxeo and Redis](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_nuxeo-and-redis_index) and [Redis Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_redis-configuration_index) pages.

## Elasticsearch

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Nuxeo Platform Version:</th>
<th>LTS 2021</th>
<th>LTS 2019</th>
<th>LTS 2017</th>
<th>LTS 2016</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Elasticsearch</strong></td>
<td>Library: 7.9.2<br> Cluster: 7.x with x &gt;= 7 RestClient protocol only (Elastic ensures forward compatibility on minor version, 7.7 has been validated).</td>
<td>Library: 6.5.3<br> Cluster: <ul><li>6.5.x to 6.8.x when using the RestClient protocol.</li> <li>6.5.x when using the TransportClient.</li></ul></td>
<td>Library: 5.6.3<br> Cluster: 5.6.x</td>
<td><strong>From 8.1 to 8.3:</strong><br> Library: 1.5.2<br> Cluster: 1.5.2 to 1.7.x<br> <strong>From 8.10:</strong><br> Library: 2.3.5<br> Cluster: 2.3.x to 2.4.x</td>
</tr>
</tbody>
</table>

More information can be found on the [Elasticsearch Setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_elasticsearch-setup_index) page.

## Kafka

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Nuxeo Platform Version:</th>
<th>LTS 2021</th>
<th>LTS 2019</th>
<th>LTS 2017</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Kafka</strong></td>
<td>Library: 2.8.1 scala 2.12.3<br> Cluster: 1.x, 2.x, 3.x</td>
<td>Library: 2.1.1 scala 2.12 since HF15<br> Library: 2.1.0 scala 2.12 from HF01 to HF14<br> Cluster: 1.x, 2.x, 3.x</td>
<td>Library: 1.0.0 scala 2.11<br> Cluster: 1.x, 2.0.0</td>
</tr>
</tbody>
</table>

Kafka supports backward and forward compatibility, though we advise to use the latest available stable version.

## Browsers

Depending on the user interface addon or applications you use, the browser requirements can differ. See the relevant pages:

- [Nuxeo JSF UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_nuxeo-jsf-ui_index)
- [Nuxeo Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-overview_index)
