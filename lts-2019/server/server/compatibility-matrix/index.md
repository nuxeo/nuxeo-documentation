---
"ft:title": "Compatibility Matrix"
"ft:originId": "nuxeo_nxdoc_1010_compatibility-matrix_index"
---
<!-- source: nxdoc\1010\compatibility-matrix\index.html -->

## Java

Supported Java versions: **JDK 8** and **JDK 11** (Oracle's JDK or OpenJDK).

As for any software, we very strongly recommend upgrading to the latest bugfix version of the JDK for any given major version, for instance the latest bugfix version of Java 8 was 8u112 (1.8.0_112) at the time of this writing.

More information is available from the [Installation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installation_index) page.

## Databases

The Nuxeo Platform supports the following databases:

- MariaDB 10.1 and 10.3
- MongoDB 3.4 and 4.2
- MySQL 5.7 and 8.0
- Oracle 12c and 18c
- PostgreSQL 9.6 and 11
- SQL Server 2014 and 2017

**Notes**

Nuxeo Platform will likely work with greater versions of the aforementioned databases. Do not hesitate to inform Nuxeo support of your attempts with different versions. More information can be found on the [Database Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_database-configuration_index) page.<br> Note that Nuxeo Server is shipped with an embedded H2 database, for quick evaluation purposes. One of the listed databases is required for a production set up or for a more thorough evaluation, like performance testing.

<!--
<div class="callout warning nuxeo"><div class="heading">MongoDB 4.4</div><div>Nuxeo Platform LTS 2019 (10.10) is not, and will never be, compatible with MongoDB 4.4 as it brings breaking changes and prevents the LTS 2019 version from working properly.
</div></div>
-->

## Application Servers

Nuxeo Platform can be based on [Tomcat](http://tomcat.apache.org/). The supported version is:

- Tomcat 9.0.14

Nuxeo is shipped with an embedded Tomcat server.

## Redis

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Nuxeo Platform Version:</th>
<th>LTS 2019</th>
<th>LTS 2017</th>
<th>LTS 2016</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Redis</strong></td>
<td>2.8.x <br> 3.0.x <br> 3.2.x <br> 4.0.x</td>
<td>2.8.x <br> 3.0.x <br> 3.2.x <br> 4.0.x</td>
<td>2.8.x <br> 3.0.x <br> 3.2.x <br> 4.0.x</td>
</tr>
</tbody>
</table>

More information can be found on the [Nuxeo and Redis](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeo-and-redis_index) and [Redis Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_redis-configuration_index) pages.

## Elasticsearch

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Nuxeo Platform Version:</th>
<th>LTS 2019</th>
<th>LTS 2017</th>
<th>LTS 2016</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Elasticsearch</strong></td>
<td>Library: 6.5.3<br> Cluster: <ul><li>6.5.x to 6.8.x when using the RestClient protocol.<br></li> <li>6.5.x when using the TransportClient.<br></li></ul></td>
<td>Library: 5.6.3<br> Cluster: 5.6.x</td>
<td><strong>From 8.1 to 8.3:</strong><br> Library: 1.5.2<br> Cluster: 1.5.2 to 1.7.x<br> <strong>From 8.10:</strong><br> Library: 2.3.5<br> Cluster: 2.3.x to 2.4.x</td>
</tr>
</tbody>
</table>

!!! Caution
    Note that there are [known problems](https://jira.nuxeo.com/browse/NXP-25252) on using the following stack:

    - Elasticsearch 6.3.0
    - Java 10
    - Amazon latest generation instance type (c5 or m5)

    For now you should either use c4 instance either c5 with java 8.


More information can be found on the [Elasticsearch Setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_elasticsearch-setup_index) page.

## Kafka

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Nuxeo Platform Version:</th>
<th>LTS 2019</th>
<th>LTS 2017</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Kafka</strong></td>
<td>Library: 2.1.1 scala 2.12 since HF15<br> Library: 2.1.0 scala 2.12 from HF01 to HF14<br> Cluster: 1.x, 2.x</td>
<td>Library: 1.0.0 scala 2.11<br> Cluster: 1.x, 2.0.0</td>
</tr>
</tbody>
</table>

Kafka supports backward and forward compatibility a cluster >= 1.0.0 works, we still advice to use the latest available stable version.

## Browsers

Depending on the user interface addon or applications you use, the browser requirements can differ. See the relevant pages:

- [Nuxeo JSF UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-jsf-ui_index)
- [Nuxeo Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-overview_index)
