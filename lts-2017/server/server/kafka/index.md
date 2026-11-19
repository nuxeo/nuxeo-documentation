---
"ft:title": "Kafka"
"ft:originId": "nuxeo_nxdoc_910_kafka_index"
---
<!-- source: nxdoc\910\kafka\index.html -->

Kafka configuration and integration with Nuxeo.

## Kafka Setup

[Nuxeo Stream](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_nuxeo-stream_index) (introduced in Nuxeo 9.3) requires [Kafka 1.0.x](https://kafka.apache.org/).

In addition to a Kafka broker access Nuxeo Stream will also require a Zookeeper access.

Kafka broker need to be tuned a bit:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Kafka broker options</th>
<th>default</th>
<th>recommended</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>offsets.retention.minutes</code></td>
<td><code>1440</code></td>
<td><code>20160</code></td>
<td>The default offset retention is only 1 day, without activity for this amount of time the current consumer offset position is lost and all messages will be reprocessed. To prevent this we recommend to use a value 2 times bigger as <code>log.retention.hours</code>, so by default 14 days or <code>20160</code>. See <a href="https://issues.apache.org/jira/browse/KAFKA-3806">KAFKA-3806</a> for more information.</td>
</tr>
<tr>
<td><code>log.retention.hours</code></td>
<td><code>168</code></td>
<td></td>
<td>The default log retention is 7 days. If you change this make sure you update <code>offset.retention.minutes</code>.</td>
</tr>
<tr>
<td><code>auto.create.topics.enable</code></td>
<td><code>true</code></td>
<td></td>
<td>This is not a requirement for Log, because topic are created from Zookeeper.</td>
</tr>
</tbody>
</table>

## Kafka Configuration

Access, consumer and producer properties are registered using the Nuxeo `KafkaConfigService` extension point:

```
<?xml version="1.0"?>
<component name="my.project.kafka.contrib">
  <extension target="org.nuxeo.runtime.stream.kafka.service" point="kafkaConfig">
    <kafkaConfig name="default" zkServers="localhost:2181" topicPrefix="nuxeo-">
      <producer>
        <property name="bootstrap.servers">localhost:9092</property>
      </producer>
      <consumer>
        <property name="bootstrap.servers">localhost:9092</property>
        <property name="request.timeout.ms">65000</property>
        <property name="max.poll.interval.ms">60000</property>
        <property name="session.timeout.ms">20000</property>
        <property name="heartbeat.interval.ms">1000</property>
        <property name="max.poll.records">50</property>
      </consumer>
    </kafkaConfig>
  </extension>
</component>
```

Here are some important properties:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Consumer options</th>
<th>default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>bootstrap.servers</code></td>
<td><code>localhost:9092</code></td>
<td>A list of host/port pairs to use for establishing the initial connection to the Kafka cluster.</td>
</tr>
<tr>
<td><code>enable.auto.commit</code></td>
<td><code>false</code></td>
<td>The module manages the offset commit this is always set to <code>false</code>.</td>
</tr>
<tr>
<td><code>auto.offset.reset</code></td>
<td><code>earliest</code></td>
<td>This option is always set to <code>earliest</code></td>
</tr>
<tr>
<td><code>request.timeout.ms</code></td>
<td><code>30000</code></td>
<td>Requests timeout between client and Kafka brokers.</td>
</tr>
<tr>
<td><code>max.poll.interval.ms</code></td>
<td><code>300000</code></td>
<td>Consumers that don&#x27;t call poll during this delay are removed from the group.</td>
</tr>
<tr>
<td><code>session.timeout.ms</code></td>
<td><code>10000</code></td>
<td>Consumers that don&#x27;t send heartbeat during this delay are removed from the group.</td>
</tr>
<tr>
<td><code>heartbeat.interval.ms</code></td>
<td><code>3000</code></td>
<td>Interval between heartbeats.</td>
</tr>
<tr>
<td><code>max.poll.records</code></td>
<td><code>2</code></td>
<td>Can be adjusted to make sure the poll interval is respected.</td>
</tr>
<tr>
<td><code>group.initial.rebalance.delay.ms</code></td>
<td><code>3000</code></td>
<td>Delay for the initial consumer rebalance.</td>
</tr>
<tr>
<td><code>subscribe.disable</code></td>
<td><code>false</code></td>
<td>Not a Kafka option, used by the module to disable the dynamic assignment, when this option is <code>true</code> LogManager will only support static partition assignment.</td>
</tr>
</tbody>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Producer options</th>
<th>default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>acks</code></td>
<td><code>1</code></td>
<td>The number of acknowledgments the producer requires the leader to have received before considering a request complete.</td>
</tr>
<tr>
<td><code>compression.type</code></td>
<td><code>none</code></td>
<td>Valid values are none, gzip, snappy, or lz4. Compression is of full batches of data, so the efficacy of batching will also impact the compression ratio (more batching means better compression).</td>
</tr>
<tr>
<td><code>default.replication.factor</code></td>
<td><code>1</code></td>
<td>Not a Kafka option, used by Nuxeo to set the topic replication factor when creating a new topic.</td>
</tr>
</tbody>
</table>

!!! Caution
    Make sure that you set properly the `default.replication.factor`, the default value is `1` which means NO replication. With replication factor N, Kafka will tolerate up to N-1 server failures without losing record. For instance if you have 3 brokers in your cluster a replication factor of 2 will tolerate a server failure.


Please refer to the Kafka documentation about the [consumer and producer options](https://kafka.apache.org/documentation#configuration) and [replication](https://kafka.apache.org/documentation/#replication) for more information.

## "No Redis" Nuxeo cluster

Redis is used for different things in Nuxeo, among them as a default key value provider. For now there is only one alternative for this service and it requires to use MongoDB.

Here is a possible "No Redis" Nuxeo cluster configuration:

```
# We use mongodb, this will switch the keyvalue provider and lock manager to mongodb:
# nuxeo.keyvalue.provider=mongodb
# nuxeo.lock.manager=mongodb
nuxeo.templates=mongodb,default

# Enable Kafka
kafka.enabled=true
kafka.bootstrap.servers=my-kafka-broker:9092

# Enable the StreamWorkManager
nuxeo.stream.work.enabled=true

# Use the Stream PubSub provider
# this will be used by cache and dbs invalidation
nuxeo.pubsub.provider=stream

# Just to make it clear
nuxeo.redis.enabled=false
```

The Kafka topic used by the PubSub Provider don't need to have a 7 days retentions, it is used to send instant message and its retention can be reduced at the Kafka level to 2 hours:

```
$KAFKA_HOME/bin/kafka-configs.sh --zookeeper <zk_host> --alter --entity-type topics --entity-name nuxeo-pubsub --add-config retention.ms=7200000
```
