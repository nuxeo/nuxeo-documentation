---
"ft:title": "Deployment Options"
"ft:originId": "nuxeo_nxdoc_810_deployment-options_index"
---
<!-- source: nxdoc\810\deployment-options\index.html -->

In this section, the different deployment possibilities are described.

Thanks to Nuxeo Runtime and to the bundle system, the Nuxeo Platform deployment can be adapted to your needs:

- Deploy only the bundles you really need
- Deploy on multiple servers if needed
- Deploy on multiple infrastructures: Tomcat, Pojo, unit tests

## Simple Deployment

For a simple deployment you have to define the target deployment platform:

- Define the target Nuxeo distribution:

    - Bare server
    - JSF UI
    - Web UI

- Define the target deployment platform:

    - Prepackaged Tomcat Server (including Nuxeo + Transaction manager + JCA + Pooling)
    - Static WAR (see [Understanding Bundles Deployment](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_understanding-bundles-deployment_index))
    - Embedded mode (mainly for unit tests, but also used for some client side deployment)


The default Tomcat packaging is actually not a bare Tomcat. The Tomcat that is shipped with Nuxeo contains:

- A JTA Transaction Manager
- A JCA pool manager

In most of the case, the Nuxeo server is behind a reverse proxy that is used to provide:

- HTTPS/SSL encryption
- HTTP caching
- URL rewritting

<img src="../images/reverse.png" alt="image" width="500">

Additionally, when some clients use a WAN to access the server, the reverse proxy can also be used to protect the server against slow connections that may use server side resources during a long time.

## Storage Alternatives

Nuxeo Platform is pluggable so that it can be adapted to different deployment environments and use cases.

This means you can define *"where you want to manage your data"* and because the answer may depend on the type of data, Nuxeo Platform provides different types of backend for different types of storage.

### Document Storage

You can configure

- Where you store the Document meta-data and hierarchy

    - SQL Database (PostgresSQL, Oracle, MSSQL, MySQL, Amazon RDS)
    - MongoDB

- Where you store the binary streams (the files you attach to documents)

    - Simple FileSystem
    - SQL Database
    - S3, Azure
    - Leveraging Content Delivery Networks for caching content securely all around the globe.


<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><img src="../images/VCS1.png" alt="" width="200"></th>
<th><img src="../images/VCS2.png" alt="" width="200"></th>
<th><img src="../images/DBS.png" alt="" width="200"></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong><em>PosgreSQL + FileSystem</em></strong></td>
<td><em><strong>Oracle + S3</strong></em></td>
<td><em><strong>MongoDB + S3</strong></em></td>
</tr>
</tbody>
</table>

### Indexes

You can also select where you store the indexes (including the full-text)

- SQL Database
- Elasticsearch

<img src="../images/ES-Single.png" alt="image" width="300">

Since 6.0, the default configuration uses Elasticsearch.

### Others

In the same logic, you can choose:

- Where you store the caches and the transient data

    - In Memory (per instance basis)
    - Redis (shared memory)

- Where you store [Users and Groups](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_data-lists-and-directories_index)

    - SQL Database
    - LDAP
    - Mix of both
    - External system


## Scalability and High Availability

### Cluster HA

In order to manage scale out and HA, the Nuxeo Platform provides a simple clustering solution.

When cluster mode is enabled, you can have several Nuxeo Platform nodes connected to the same database server: you can then simply add more Nuxeo Server if you need to serve more requests.

Nuxeo Repository cluster mode manages the required cache invalidation between the nodes. There is no need to activate any application server level cluster mode: cluster mode works even without application server.

The default caching implementation uses simple JVM Memory, but we also have alternate implementation for specific use cases.

Depending on the UI framework used for presentation layer, the network load balancing may need to be stateful.

Typically:

- JSF Backoffice UI is stateful,
- WebEngine and HTML/JS based UI are mainly stateless.

Anyway, even with JSF:

- Authentication can be transparent if you use a SSO system,
- The Nuxeo Platform knows how to restore a JSF view from a URL (most Nuxeo JSF views are bound to REST URLs).

When running in Cluster mode, the usage of Redis is strongly recommended since it allows to:

- Share caches between the nodes

    - Making the caches more efficient
    - Avoiding invalidation issues

- Share the [Work](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_work-and-workmanager_index) queues (all the asynchronous jobs that have been scheduled)

<img src="../images/Cluster-Redis.png" alt="image" width="500">

In this architecture the Database server is still a Single Point of Failure.

To correct that, you have several options:

- Use Nuxeo Clustering + Database replication as described below
- Use Nuxeo Clustering + a Clusterized database (like Oracle RAC)
- Use Nuxeo Clustering + a distributed/failsafe Database like MongoDB

!!! Tip
    For more information, please see the page [Setting up a HA Configuration Using the Nuxeo Platform and PostgreSQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_setting-up-a-ha-configuration-using-the-nuxeo-platform-and-postgresql_index).


### Scaling out Processing

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><img src="../images/cluster.png" alt="" width="500"></th>
<th>Nuxeo Cluster system by itself allows to scale out processing: you can add new Nuxeo nodes as the number of requests increase.</th>
</tr>
</thead>
</table>

### Dedicated Processing Nodes

The async tasks can be managed in a distributed way using the [WorkManager](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_work-and-workmanager_index) and Redis.

This can be used to have some nodes of the Cluster dedicated to some heavy processing like Picture or Video conversions.

<img src="../images/dedicated.png" alt="image" width="500">

Having such a demarcation between nodes is also a good way to be sure that async processing won't slow down Interactive processing.

### Scaling out the Storage

As seen before, it is easy to scale out processing on Nuxeo Platform.

<img src="../images/Cluster-Big.png" alt="image" width="300">

However, at some point, you may also need to be able to scale out the Storage layer: we provide several options for that.

#### Scaling the Queries

When correctly configured, most databases can handle a heavy load of Store and Retrieve operations: the first bottleneck is usually complex queries.

So, a first solution to Scale out the Storage Layer is to split the work between:

- The DataBase

    - Focus on Store & Retrieve operation
    - Small technical queries

- Elasticsearch index

    - Handle complex search used to build the screens
    - Can also be used to retrieve the document that is fully stored in the index.


At the Nuxeo level, directing a query to the Repository Database or to Elasticsearch is just a matter of configuration: code and query remain the same.

This approach allows to leverage Elasticsearch capability:

- Very fast query engine
- Capability to scale out easily

<img src="../images/Cluster-ES.png" alt="image" width="500">

#### Sharding on several Databases

Unlike Nuxeo Nodes, the Database server nodes can not be simply added to handle more load:

- Multi-masters SQL DB architecture (like Oracle RAC) work but don't really provide scale out, only HA.
- Leveraging replicated ReadOnly SQL DB nodes is complex in terms of transaction management

However, the Nuxeo Platform does provide a way to scale out the data: using several repositories. The idea is that a single Nuxeo application can be bound to several repositories, each repository being a DB instance and a BlobStore. So, if one application is connected to two repositories, the data will be partitioned between two couples (ex: (DB+FS) + (DB+S3) ).

The repositories are like mount points: The default configuration is to have only one repository named "Default Repository" and mounted under `/default/`. But you can add new repositories as needed. These new repositories will appear inside the application as several content roots. This typically means that when accessing a document, you have to know what is the host repository.

Typical use cases for data partitioning include:

**Selecting your storage type according to the needs**

- Partitioning between Live and Archive documents:

    - Archive

        - Storage: slower but massive cheap storage that can scale
        - Indexes: add indexes on the database to make search faster (few Write)

    - Live

        - Storage: fast storage to make work faster, lower volume
        - Indexes: fast database with few index to maximize write speed

- Partitioning between read-only and read-write repositories

    - Have a read-write repository
    - Have a read-only replicated repository


**Selecting the storage according to the isolation policy**

- Data for "clientX" goes in "repositoryX"
- Partitioning between types of documents or document status:

    - Published documents in a public repository
    - Working documents in a restricted repository


This data partitioning is visible to user, but thanks to Elasticsearch we can provide a unified Index

<img src="../images/multi.png" alt="image" width="500">

This type of sharing has recently been tested during a performance benchmark using 10 PostgreSQL databases to reach a total of [1 Billion documents](http://www.nuxeo.com/blog/one-billion-documents/).

<img src="../images/1B.png" alt="image" width="500">

#### Leveraging NoSQL and Distributed Storage

One the key advantages of NoSQL Storage like MongoDB is that they allow to scale out by simply adding nodes to the cluster and propose natively sharding on the nodes.

## Cloud & PaaS and Deployment Automation

### Nuxeo & AWS

To be able to run efficiently on the Cloud, you need to be able to use as much as possible the infrastructure of the Cloud Provider: in the case of AWS, there are a lot of services that you want to be able to use.

Nuxeo Platform, makes it easy since:

- We are standard based
- The pluggable component model (Extension Point) allows to easily change backend implementation when needed

That's why leveraging AWS infrastructure was almost a natural fit for Nuxeo:

- Meta-Data Store: Oracle RDS or PostgreSQL RDS

    - Native plug (nothing specific to AWS)

- Binary Store: S3 Binary Store

    - Our BinaryManager is pluggable and we use it to leverage the S3 Storage capabilities

- Cache: ElasticCache / Redis

    - Our cache infrastructure is pluggable to support Redis
    - Our distributed Job queuing was already Redis based


The same idea is true for all the Cloud Specific services like provisioning and monitoring.

We try to provide everything so that the deployment in the target IaaS is easy and painless:

- Nuxeo is packaged as Debian packages (this is one of the available packaging)

    - We can easily setup Nuxeo on top of AMI
    - We can use CloudFormation

- Nuxeo exposes its metrics via JMX

    - CloudWatch can monitor Nuxeo
    - We can use AutoScaling


### Platform as a Service and nuxeo.io

Cloud infrastructure pricing is a complex task: you just need to take a look at the AWS pricing rules to be convinced of that.

However, there are great optimizations opportunities:

- Reserved instance are significantly cheaper if you can commit in long term
- Sport instances can be a great solution if you can cope with their transient nature

Being able to leverage these opportunities implies to distribute the applications parts across enough VM so that:

- You can use all the resources available
- You can loose VMs without breaking the system

At Nuxeo, we use Docker to multiplex several Nuxeo Applications on top of a set of AWS VMs running CoreOS.

Using this architecture provide high resilience, fast scale out and a very efficient performance / cost ratio.

This was one of the starting point of the[nuxeo.io](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_platform-as-a-service_index)architecture that uses [Docker](http://www.nuxeo.com/blog/docker-containers-nuxeo-part-1/) to provide on demande Nuxeo Platform deployment.

## Other Deployment Options

### Hot Standby (DRP)

If you want to provide a Disaster Recovery Plan, you need to host two separated Nuxeo infrastructures and be sure you can switch from one to an another in case of problem.

The first step is to deploy two Nuxeo infrastructures on two hosting sites. These infrastructure can be mono-VM, cluster or multi-VM. The key point is to provide a way for each hosting site to have the same vision of the data:

- SQL data stored in the SQL database server,
- Filesystem data.

Because Nuxeo storage VCS+Filesystem is safe, you can use a replication system between the two sites. Basically, you can use the replication/standby solution provided by the database server you choose. This replication tool just has to be transactional.

For the filesystem, any replication system like RSync can be used.

Because the blobs are referenced by their digest in the database, you don't have to care about synchronization between the DB and FS: In the worst case, you will have blobs that are not referenced by the DB on the replicated site.

This kind of DRP solution has been successfully tested in production environment using:

- PosgreSQL stand-by solution (WAL shipping),
- RSync for the file system.

<img src="../images/HA.jpg" alt="image" width="500">

!!! Note
    The Warm standby DB nodes are not used by Nuxeo active nodes.


### Read-Only Synchronization

The Nuxeo Platform being flexible, you can use several add-ons together to achieve a complex architecture:

- Use `nuxeo-platform-sync` to create a read-only copy of a remote repository;
- Use remote plublisher to push information between two distant Nuxeo instances;
- Use multi-repository support to segregate Local vs Central data.

<img src="../images/distant.png" alt="image" width="500">

**Related pages in this documentation**

- [Understanding Bundles Deployment](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_understanding-bundles-deployment_index)
- [Platform as a Service](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_platform-as-a-service_index)
- [Nuxeo and Redis](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_nuxeo-and-redis_index)
- [Nuxeo Clustering Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_nuxeo-clustering-configuration_index)
