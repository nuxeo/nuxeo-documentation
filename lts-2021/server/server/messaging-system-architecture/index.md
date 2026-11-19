---
"ft:title": "Messaging system"
"ft:originId": "nuxeo_nxdoc_2021_messaging-system-architecture_index"
---
<!-- source: nxdoc\2021\messaging-system-architecture\index.html -->

Different Nuxeo services rely on a messaging system, this is the case for the **WorkManager**, **Nuxeo Stream** and the **Bulk Service**, the **PubSub services** and the **KeyValue Store**.

## Concepts

When running in cluster mode, the Nuxeo nodes need to communicate so the following services work in a distributed way:

- The **[WorkManager](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_work-and-workmanager_index)** can distribute its Works among nodes and share a common state.
- **[Nuxeo Stream](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_nuxeo-stream_index)** and the **[Bulk Service](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_bulk-action-framework_index)** distribute processing among nodes and handle failover.
- The **KeyValue Store** is shared by all nodes and used by different services like the [Transient Store](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_transient-store_index).
- The **PubSub Service** is used to distribute cache invalidation among nodes.

There are two main options for the messaging system, Kafka or Redis.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th></th>
<th>Redis</th>
<th>Kafka</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>WorkManager</strong></td>
<td>Capacity limited by Redis memory</td>
<td>Recommended</td>
</tr>
<tr>
<td><strong>Nuxeo Stream/Bulk Service</strong></td>
<td>Using local file system (Chronicle Queue) processing is not distributed</td>
<td>Recommended</td>
</tr>
<tr>
<td><strong>PubSub</strong></td>
<td>Redis PubSub</td>
<td>Kafka</td>
</tr>
<tr>
<td><strong>KeyValue Store</strong></td>
<td>Redis</td>
<td>Data Storage (MongoDB or PostgreSQL)</td>
</tr>
</tbody>
</table>

Nuxeo Platform has built-in critical features (Document trashing, CSV export, document deletion etc.) relying on the Nuxeo Platform Bulk Service. The bulk service is implemented with Nuxeo Stream that provides two implementation: Kafka and Chronicle Queue.

## Recommendations

Nuxeo Stream is shipped with Kafka implementations and brings more resilience and a greater distribution capability, for example, having several consumer threads for the same queue. For this reason, **deploying Kafka is highly recommended to enable distributed processing on Nuxeo Stream and improve resiliency**.

!!! Tip
    **Kafka in the Cloud:** You can consider [Amazon MSK](https://aws.amazon.com/msk/) or [Confluent Cloud for Kafka](https://www.confluent.io/confluent-cloud) as a managed service to go with Kafka.


Consequently, we recommend:

- **Kafka** for the WorkManager, Nuxeo Stream / Bulk Service and the PubSub.
- **MongoDB** for the KeyValue Store.

## Configuration

Since Nuxeo Platform LTS 2019 (10.10), Kafka is recommended in cluster mode so the Bulk Service can be distributed and handles failover between Nuxeo nodes.

When used as WorkManager implementation you can safely stop a Nuxeo node anytime without being worried of losing any processing.

When the KeyValue store relies on the repository's backend, you don't need a Redis cluster anymore.

## Alternative configuration using Redis (No Kafka)

Technically, when not using Kafka, Nuxeo Stream relies on Chronicle Queue. Both implementations work in unit tests, but we discourage the use of Chronicle Queue on a production setup:

- The Chronicle Queue storage is local to the node, it is not replicated and in case of file system failure, scheduled processing are lost. More concretely while indexing processing is reproducible, a deletion of folders that would be missed will be missed forever. The system won’t be able to capture the user intent, in case of damage on the hard drive of the Nuxeo node.
- Asynchronous jobs (content indexing, thumbnail computations, etc…) cannot be distributed. Any processing submitted on a front node will be executed in the same node, in the same JVM, providing limited experience in case of massive bulk import, content re-indexing, bulk processing with the upcoming “Select All“ capability in user interface, up to system not responding, not serving web pages.
- Nuxeo don't provide backup restore procedures related to a set up leveraging Chronicle Queue. Nuxeo doesn’t provide recommendation on the required disk space of the Nuxeo node in case of using Chronicle Queue in production

In this last scenario:

- Redis is used for the WorkManager, the PubSub service and the KeyValue store
- Chronicle Queue runs Nuxeo Stream and its Bulk Service

**Going further**

- [Kafka configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_kafka_index)
- Redis configuration
