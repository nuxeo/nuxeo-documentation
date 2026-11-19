---
"ft:title": "Messaging system"
"ft:originId": "nuxeo_nxdoc_2023_messaging-system-architecture_index"
---
<!-- source: nxdoc\2023\messaging-system-architecture\index.html -->

Different Nuxeo services rely on a messaging system, this is the case for the **WorkManager**, **Nuxeo Stream** and the **Bulk Service**, the **PubSub services** and the **KeyValue Store**.

## Concepts

When running in cluster mode, the Nuxeo nodes need to communicate so the following services work in a distributed way:

- The **[WorkManager](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_work-and-workmanager_index)** can distribute its Works among nodes and share a common state.
- **[Nuxeo Stream](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-stream_index)** and the **[Bulk Service](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_bulk-action-framework_index)** distribute processing among nodes and handle failover. It is used by critical features such as Document trashing, CSV export, document deletion, etc.
- The **KeyValue Store** is shared by all nodes and used by different services like the [Transient Store](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_transient-store_index).
- The **PubSub Service** is used to distribute cache invalidation among nodes.

## Requirements

**Kafka** is required as a messaging system in Nuxeo LTS 2023 for all the above services except for the KeyValue Store which relies on the repository database.

!!! Tip
    **Kafka in the Cloud:** You can consider [Amazon MSK](https://aws.amazon.com/msk/) or [Confluent Cloud for Kafka](https://www.confluent.io/confluent-cloud) as a managed service to go with Kafka.


**Going further**

- [Kafka configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_kafka_index)
