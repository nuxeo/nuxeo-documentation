---
"ft:title": "Compact Architecture with Redis"
"ft:originId": "nuxeo_nxdoc_2021_compact-architecture-with-redis_index"
---
<!-- source: nxdoc\2021\compact-architecture-with-redis\index.html -->

## Architecture Description

In this architecture:

- A **load balancer** with sticky sessions is used.
- A total of two machines are prepared for the application cluster. Each machine holds a **Nuxeo server node**, a **Redis node**, and a **reverse proxy**. More machines can be added later for scalability purpose.
- Since we have **two Redis nodes**, we take advantage from it to configure Redis in [master / slave mode](https://redis.io/topics/replication).
- An **Elasticsearch cluster** with at least 3 nodes.
- A **database cluster** with at least 2 nodes.
- **Chronicle Queue** as the default implementation for Nuxeo Stream.

<!--
Source: https://lucid.app/lucidchart/8db3f1df-ea81-4796-ae42-d7f77ab3a9fd/edit?beaconFlowId=CD3C7B1BC539200B&page=0_0#
-->

<img src="../images/e8b0853a-283e-44bd-97f8-27fd16fe98b9.png" alt="1-basic-architecture.png" width="650">

This architecture can be improved by externalizing the Redis node inside a specific cluster:

<img src="../images/a48c5a80-712c-4b08-a4c2-7cbe46f48c98.png" alt="1-basic-architecture-v2.png" width="650">

## Limitations

As detailed in the [messaging system page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_messaging-system-architecture_index) this is not a recommended solution because:

- The processing done with the Bulk Service relies on Chronicle Queue which is not distributed (poor performance) and not fault tolerant.
- The WorkManager Queuing is limited by the amount of Redis memory and in case of failure Works might be lost.

**→ Jump to the [Compact architecture with Kafka](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_compact-architecture-with-kafka_index)** to:

- Remove Redis and Chronicle Queue limitations
- Benefits from Kafka advantages
