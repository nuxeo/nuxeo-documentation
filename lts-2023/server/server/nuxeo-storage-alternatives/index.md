---
"ft:title": "Nuxeo Storage Alternatives"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-storage-alternatives_index"
---
<!-- source: nxdoc\2023\nuxeo-storage-alternatives\index.html -->

Nuxeo is pluggable so that it can be adapted to different deployment environments and use cases.

This means you can define where you want to manage your data, and because the answer may depend on the type of data. Nuxeo provides different types of backends for different types of storage.

## Document Storage

You can configure:

- Where you store the document metadata and hierarchy

    - SQL Database (PostgresSQL, Oracle, MSSQL, MySQL, Amazon RDS)
    - MongoDB

- Where you store the binary streams (the files you attach to documents)

    - Simple FileSystem
    - S3, Azure
    - Leveraging Content Delivery Networks for caching content securely all around the globe.


<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-storage-alternatives/VCS1.png" alt="" width="200"> --></th>
<th><!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-storage-alternatives/DBS.png" alt="" width="200"> --></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong><em>PosgreSQL + FileSystem</em></strong></td>
<td><em><strong>MongoDB + S3</strong></em></td>
</tr>
</tbody>
</table>

## Indexes

You can also select where you store the indexes (including the full-text)

- SQL Database
- Elasticsearch

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-storage-alternatives/ES-Single.png" alt="image" width="300"> -->

Since 6.0, the default configuration uses Elasticsearch.

## Others

In the same logic, you can choose:

- Where you store the caches and transient data

    - In Memory (per instance basis)
    - [Transient Store](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_transient-store_index)

- Where you store [Users and Groups](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_data-lists-and-directories_index)

    - SQL Database
    - LDAP or Active Directory
    - Mix of both
    - External system

- Where you store the audit log entries

    - In Elasticsearch
    - In the database
