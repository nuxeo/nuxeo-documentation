---
"ft:title": "Compatibility Matrix"
"ft:originId": "nuxeo_nxdoc_810_compatibility-matrix_index"
---
<!-- source: nxdoc\810\compatibility-matrix\index.html -->

## Java

Java Supported versions: JDK 1.8.0_112 (Oracle's JDK or OpenJDK) and greater

As for any software, we very strongly recommend upgrading to the latest bugfix version of the JDK for a given major version, for instance the latest bugfix version of Java 8 was 8u112 (1.8.0_112) at the time of this writing.

Java 7 has been declared EOL (End Of Life) by Oracle and should only be used if there is no other recourse. Java 9 EA (Early Access) is not yet supported.

More information on the page [Installation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_installation_index).

## Databases

The Nuxeo Platform supports the following databases.

- MariaDB 10.1
- MarkLogic 8.0
- MongoDB 3.2
- MySQL 5.7
- Oracle 12c
- PostgreSQL 9.5
- SQL Server 2014

**Notes**

The Nuxeo Platform is likely to work with greater versions of related databases. Do not hesitate to inform the Nuxeo support of your attempts with different versions. More information on the page [Database Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_database-configuration_index).<br> Note that Nuxeo Server is shipped embedding H2 database, for quick evaluation purpose. One of the listed databases is required for a production set up or for more serious evaluation like performance testing.

## Application Servers

The Nuxeo Platform can be based on [Tomcat](http://tomcat.apache.org/). Supported version is:

- Tomcat 7.0.69

Nuxeo is shipped with an embedded Tomcat server.

## Redis

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th></th>
<th>Nuxeo Platform LTS 2016</th>
<th>Nuxeo Platform LTS 2015</th>
<th>Nuxeo Platform 6.0</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Redis</strong></td>
<td>2.8.x <br> 3.0.x<br> 3.2.x<br> 4.0.x</td>
<td>2.8.x<br> 3.0.x<br> 3.2.x<br> 4.0.x</td>
<td>2.8</td>
</tr>
</tbody>
</table>

More information on the pages [Nuxeo and Redis](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_nuxeo-and-redis_index) and [Redis Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_redis-configuration_index).

## Elasticsearch

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th></th>
<th>Nuxeo Platform LTS 2016</th>
<th>Nuxeo Platform LTS 2015</th>
<th>Nuxeo Platform 6.0</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Elasticsearch</strong></td>
<td><strong>From 8.1 to 8.3:</strong><br> Library: 1.5.2<br> Cluster: 1.5.2 to 1.7.x<br> <strong>From 8.10:</strong><br> Library: 2.3.5<br> Cluster: 2.3.x</td>
<td>Library: 1.5.2<br> Cluster: 1.5.2 to 1.7.x</td>
<td>Library: 1.1.2<br> Cluster: 1.1.2 to 1.7.x</td>
</tr>
</tbody>
</table>

More information on the page [Elasticsearch Setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_elasticsearch-setup_index).

## Browsers

Depending on the user interface addon or applications you use, the browsers requirements can differ. See the relevant pages:

- [Nuxeo JSF UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-jsf-ui_index)
- [Nuxeo Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index)
