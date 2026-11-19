---
"ft:title": "Compatibility Matrix"
"ft:originId": "nuxeo_nxdoc_910_compatibility-matrix_index"
---
<!-- source: nxdoc\910\compatibility-matrix\index.html -->

## Java

Supported Java versions: **JDK 1.8.0_112** (Oracle's JDK or OpenJDK) and greater

As for any software, we very strongly recommend upgrading to the latest bugfix version of the JDK for any given major version, for instance the latest bugfix version of Java 8 was 8u112 (1.8.0_112) at the time of this writing.

!!! Caution
    Java 7 has been declared EOL (End Of Life) by Oracle and should only be used if there is no other recourse. Java 9 EA (Early Access) is not yet supported.


More information is available from the [Installation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_installation_index) page.

## Databases

The Nuxeo Platform supports the following databases.

- MariaDB 10.1
- MarkLogic 8.0
- MongoDB 3.4 and 4.2
- MySQL 5.7
- Oracle 12c
- PostgreSQL 9.6
- SQL Server 2014

**Notes**

Nuxeo Platform will likely work with greater versions of the aforementioned databases. Do not hesitate to inform Nuxeo support of your attempts with different versions. More information can be found on the [Database Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_database-configuration_index) page.<br> Note that Nuxeo Server is shipped with an embedded H2 database, for quick evaluation purposes. One of the listed databases is required for a production set up or for a more thorough evaluation, like performance testing.

## Application Servers

Nuxeo Platform can be based on [Tomcat](http://tomcat.apache.org/). The supported version is:

- Tomcat 8.5.23

Nuxeo is shipped with an embedded Tomcat server.

## Redis

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Nuxeo Platform Version:</th>
<th>LTS 2017</th>
<th>LTS 2016</th>
<th>LTS 2015</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Redis</strong></td>
<td>2.8.x <br> 3.0.x <br> 3.2.x <br> 4.0.x</td>
<td>2.8.x <br> 3.0.x <br> 3.2.x <br> 4.0.x</td>
<td>2.8.x<br> 3.0.x <br> 3.2.x <br> 4.0.x</td>
</tr>
</tbody>
</table>

More information can be found on the [Nuxeo and Redis](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_nuxeo-and-redis_index) and [Redis Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_redis-configuration_index) pages.

## Elasticsearch

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Nuxeo Platform Version:</th>
<th>LTS 2017</th>
<th>LTS 2016</th>
<th>LTS 2015</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Elasticsearch</strong></td>
<td>Library: 5.6.3<br> Cluster: 5.6.x</td>
<td><strong>From 8.1 to 8.3:</strong><br> Library: 1.5.2<br> Cluster: 1.5.2 to 1.7.x<br> <strong>From 8.10:</strong><br> Library: 2.3.5<br> Cluster: 2.3.x to 2.4.x</td>
<td>Library: 1.5.2<br> Cluster: 1.5.2 to 1.7.x</td>
</tr>
</tbody>
</table>

More information can be found on the [Elasticsearch Setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_elasticsearch-setup_index) page.

## Kafka

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Nuxeo Platform Version:</th>
<th>LTS 2017</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Kafka</strong></td>
<td>Library: 1.0.0 scala 2.11<br> Cluster: 1.x, 2.0.0</td>
</tr>
</tbody>
</table>

## Browsers

Depending on the user interface addon or applications you use, the browser requirements can differ. See the relevant pages:

- [Nuxeo JSF UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-jsf-ui_index)
- [Nuxeo Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-overview_index)
