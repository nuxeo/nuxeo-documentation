---
"ft:title": "Install in Kubernetes With Nuxeo Helm Chart"
"ft:originId": "nuxeo_nxdoc_2023_kubernetes-helm-chart_index"
---
<!-- source: nxdoc\2023\kubernetes-helm-chart\index.html -->

## Introduction

The [Nuxeo Helm Chart](https://github.com/nuxeo/nuxeo-helm-chart/) allows to install Nuxeo Platform on a [Kubernetes](https://kubernetes.io/) cluster using the [Helm](https://helm.sh/) package manager.

Currently, there is a single version of this chart for all maintained versions of Nuxeo, e.g.: 2023, 2021.

## TL;DR

```
helm repo add nuxeo https://packages.nuxeo.com/repository/helm-releases-public/
helm install my-release nuxeo/nuxeo
```

!!! Caution
    **PRIVATE IMAGE:** The default Docker image referenced by this chart is hosted in our private [Docker registry](https://packages.nuxeo.com/#browse/search/docker=attributes.docker.imageName%3Dnuxeo%2Fnuxeo%20AND%20attributes.docker.imageTag%3D2023%20AND%20repository_name%3Ddocker-private). If you are a Nuxeo client, please ask access to the registry through a support ticket. If not, contact your Nuxeo administrator or Nuxeo sales representative to get access to this image.


## Scope

By default, this chart deploys the strict minimum to have Nuxeo running with:

- A single Nuxeo node.
- [emptyDir](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir) volume for binaries.
- H2 database.
- Opensearch embedded.
- Memory-only WorkManager and Nuxeo Streams.

To make a production-ready deployment of Nuxeo in Kubernetes, please read the sections below:

- Architecture
- Full Deployment
- Parameters

## Architecture

Nuxeo can be deployed as a *single node* or *API-Worker* architecture, depending on the `architecture` parameter value.

### Single Node

When setting `architecture=singleNode`, which is the default, the Nuxeo pod(s) handle the whole workload without any differentiation: HTTP requests and asynchronous processing (Nuxeo workers and stream processing). This is implemented by setting these `nuxeo.conf` properties in the chart's ConfigMap:

```
nuxeo.stream.processing.enabled=true
nuxeo.work.processing.enabled=true
```

Note that Clustering can be enabled by setting a number of replicas greater than 1, using the `replicaCount` parameter (default: `1`). Enabling clustering in a *single node* architecture only allows to have mulitple Nuxeo pods, yet they are all "versatile", handling both the HTTP requests and asynchronous processing. To differentiate the Nuxeo pods according to the type of workload, please us the *API-Worker* architecture.

### API-Worker

When setting `architecture=api-worker`, the Nuxeo pod(s) are differentiated according to the type of workload: the *API* pods exclusively handle HTTP requests, whereas the *Worker* pods exclusively handle asynchronous processing. This is implemented by setting different `nuxeo.conf` properties for each type of pod in the chart's ConfigMap:

*API* pods:

```
nuxeo.stream.processing.enabled=false
nuxeo.work.processing.enabled=false
```

*Worker* pods:

```
nuxeo.stream.processing.enabled=true
nuxeo.work.processing.enabled=true
```

The number of pods is set by the following parameters:

- Number of *API* pods: `replicaCount` (default `1`)
- Number of *Worker* pods: `workerCount` (unset by default)

In an *API-Worker* architecture, Clustering is necessarily enabled.

## Clustering

Clustering is enabled for an *API-Worker* architecture or a *Single Node* architecture with multiple replicas (`replicaCount` > `1`).

When clustering is enabled, the following `nuxeo.conf` properties are set in the chart's ConfigMap:

```
nuxeo.cluster.enabled=true
nuxeo.cluster.nodeid=POD_UID
```

When installing the chart, an error occurs if all three conditions below are **not** met:

1. A cloud provider is enabled for binary storage, by setting either `googleCloudStorage.enabled=true` or `amazonS3.enabled=true`.
2. A database is enabled for metadata storage, by setting either `mongodb.enabled=true` or `postgresql.enabled=true`.
3. Kafka is enabled for the WorkManager, PubSub Service and Nuxeo Streams, by setting `kafka.enabled=true`.

Also, if Ingress is enabled with `ingress.enabled=true`, the following warning will guide you:

```
Nuxeo needs sticky session for cookie to work correctly. Unfortunately, this can not be achieved by the Nuxeo Helm Chart as it depends on your Ingress controller. See below some examples:
* NGINX - add the annotation below to the ingress:
    ingress:
      annotations:
        nginx.ingress.kubernetes.io/affinity: "cookie"
* Traefik - add the annotation below to the service:
    service:
      annotations:
        traefik.ingress.kubernetes.io/service.sticky.cookie: "true"
```

## Installing the Chart

The `nuxeo` chart can be installed either:

- Remotely, from the [Nuxeo Helm chart](https://packages.nuxeo.com/#browse/browse:helm-releases-public) repository.
- Locally, from a checkout of the [nuxeo-helm-chart](https://github.com/nuxeo/nuxeo-helm-chart/) GitHub repository.

### Remote Installation

To install the chart from the Nuxeo Helm chart respository, add this repository to the Helm configuration:

```
helm repo add nuxeo https://packages.nuxeo.com/repository/helm-releases-public/
```

Then, use `nuxeo/nuxeo` as a replacement of `NUXEO_CHART` in the commands below.

### Local Installation

To install the chart from a checkout of the `nuxeo-helm-chart` GitHub repository, use `nuxeo` as a replacement of `NUXEO_CHART` in the commands below.

### Installation Command Samples

To install the chart:

```
helm install RELEASE_NAME NUXEO_CHART
```

You can override any value of the base [values.yaml](https://github.com/nuxeo/nuxeo-helm-chart/blob/master/nuxeo/values.yaml) file by creating your own `myvalues.yaml` file and pass it to the `helm install` command:

```
helm install RELEASE_NAME NUXEO_CHART --values=myvalues.yaml
```

You can also pass values directly to the `helm install` command:

```
helm install RELEASE_NAME NUXEO_CHART --set nuxeo.image.tag=x.y.z
```

For example, to install some packages using a Nuxeo CLID:

```
helm install RELEASE_NAME NUXEO_CHART --set nuxeo.packages=nuxeo-web-ui,nuxeo-drive --set nuxeo.clid=NUXEO_CLID
```

To see the templates of the installed release:

```
helm get manifest RELEASE_NAME
```

## Installation Errors

Besides possible errors when Clustering is enabled, the following errors might occur when installing the chart:

- Database mutual exclusion:

    If `mongodb.enabled=true` and `postgresql.enabled=true`, an error indicates that MongoDB and PostgreSQL databases cannot be enabled at the same time.

- Binary storage mutual exclusion:

    If two parameters are set to `true` out of these three: `googleCloudStorage.enabled`, `amazonS3.enabled`, `persistentVolumeStorage.enabled`, an error indicates that only one type of binary storage can be enabled among Google Cloud Storage, Amazon S3 and PersistentVolume.


## Installation Warnings

Besides possible warnings when Clustering is enabled, the following warnings might occur when installing the chart:

- Binary storage recommendations:

    If no cloud provider is enabled for binary storage, by setting either `googleCloudStorage.enabled=true` or `amazonS3.enabled=true`, a warning indicates that using a cloud provider for binary storage is preferred for production. In this case, if `persistentVolumeStorage.enabled=false`, an extra warning indicates that by not enabling a persistent volume for binary storage, binaries will be stored in an `emptyDir` volume, thus not surviving a pod restart.

- Binary storage persistent volume access mode:

    If `persistentVolumeStorage.enabled=true` and `persistentVolumeStorage.accessModes=["ReadWriteMany"]`, a warning indicates that enabling a persistent volume for binary storage with the `ReadWriteMany` access mode is not supported by the Nuxeo Helm Chart, and additional configuration might need to be added, looking at the [File Storage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_file-storage-architecture_index) documentation.

    If `persistentVolumeStorage.enabled=true` and `persistentVolumeStorage.accessModes=["ReadWriteOnce"]`, a warning indicates that by enabling a persistent volume for binary storage mounted with the `ReadWriteOnce` access mode, the deployment won't be able to scale up in Kubernetes.

- Log storage persistent volume access mode:

    If `logs.persistence.enabled=true`, a warning indicates that this setup is not recommended for production, a log collector being preferred.

    If `logs.persistence.enabled=true` and `logs.persistence.accessModes=["ReadWriteMany"]`, an extra warning indicates that enabling a persistent volume for log storage with the `ReadWriteMany` access mode is not supported by the Nuxeo Helm chart, and additional configuration might need to be added, otherwise every Nuxeo pod will write to the same `server.log` file.

    If `logs.persistence.enabled=true` and `logs.persistence.accessModes=["ReadWriteOnce"]`, an extra warning indicates that by enabling a persistent volume for log storage mounted with the `ReadWriteOnce` access mode, the deployment won't be able to scale up in Kubernetes.


## Upgrading an Existing Deployment

For example, to pull another Nuxeo image:

```
helm upgrade RELEASE_NAME NUXEO_CHART --set image.tag=2023.x
```

## Uninstalling the Chart

```
helm uninstall RELEASE_NAME
```

## Full Deployment

To deploy Nuxeo along with MinIO, MongoDB, Opensearch and Kafka, one way is to use [Helmfile](https://github.com/helmfile/helmfile) to deploy multiple charts. You can have a look at the [helmfile](https://github.com/nuxeo/nuxeo-helm-chart/blob/master/ci/helm/helmfile.yaml) used to test and validate a Nuxeo cluster deployment with the `cluster` environment.

To run it, you need to:

- Install the [helmfile](https://github.com/helmfile/helmfile#installation) command line.
- Clone the [nuxeo-helm-chart](https://github.com/nuxeo/nuxeo-helm-chart/) GitHub repository or download the [helm](https://github.com/nuxeo/nuxeo-helm-chart/tree/master/ci/helm) directory.
- In the `ci/helm` directory, run:

```
NAMESPACE=NAMESPACE helmfile --namespace=NAMESPACE --environment=cluster sync
```

`NAMESPACE` is the target Kubernetes namespace for the various Helm releases of the Helmfile.

The parameters of the `nuxeo` chart, such as the Nuxeo image, can be configured in the [values-nuxeo.yaml.gotmpl](https://github.com/nuxeo/nuxeo-helm-chart/blob/master/ci/helm/values/values-nuxeo.yaml.gotmpl) and [cluster.yaml.gotmpl](https://github.com/nuxeo/nuxeo-helm-chart/blob/master/ci/helm/environments/cluster.yaml.gotmpl) files.

The parameters of the `minio`, `mongodb`, `opensearch` and `kafka` charts can be configured in the [values-CHART.yaml](https://github.com/nuxeo/nuxeo-helm-chart/tree/master/ci/helm/values) files.

**Note:** These values are just sample values. The related charts need a fine-grained configuration to be suitable for production. See the available values for each one of them:

- [nuxeo](https://github.com/nuxeo/nuxeo-helm-chart/blob/master/nuxeo/values.yaml)
- [minio](https://github.com/bitnami/charts/blob/main/bitnami/minio/values.yaml)
- [mongodb](https://github.com/bitnami/charts/blob/main/bitnami/mongodb/values.yaml)
- [opensearch](https://github.com/opensearch-project/helm-charts/blob/main/charts/opensearch/values.yaml)
- [kafka](https://github.com/bitnami/charts/blob/main/bitnami/kafka/values.yaml)

## Parameters

The following tables lists the configurable parameters of this chart and their default values. Also see the [values.yaml](https://github.com/nuxeo/nuxeo-helm-chart/blob/master/nuxeo/values.yaml) file.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Parameter</th>
<th>Description</th>
<th>Default</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>image.repository</code></td>
<td>Nuxeo image name</td>
<td><code>docker-private.packages.nuxeo.com/nuxeo/nuxeo</code></td>
</tr>
<tr>
<td><code>image.tag</code></td>
<td>Nuxeo image tag</td>
<td><code>2023</code></td>
</tr>
<tr>
<td><code>image.pullSecrets</code></td>
<td>Nuxeo image registry secret names</td>
<td><code>[]</code></td>
</tr>
<tr>
<td><code>image.pullPolicy</code></td>
<td>Nuxeo image pull policy</td>
<td><code>IfNotPresent</code></td>
</tr>
<tr>
<td><code>architecture</code></td>
<td>Nuxeo architecture (<code>singleNode</code> or <code>api-worker</code>)</td>
<td><code>singleNode</code></td>
</tr>
<tr>
<td><code>strategy.type</code></td>
<td>Nuxeo deployment strategy</td>
<td><code>RollingUpdate</code></td>
</tr>
<tr>
<td><code>replicaCount</code></td>
<td>Number of Nuxeo pods</td>
<td>1</td>
</tr>
<tr>
<td><code>workerCount</code></td>
<td>Number of Nuxeo worker pods if <code>architecture=api-worker</code></td>
<td><code>nil</code></td>
</tr>
<tr>
<td><code>clusterDomain</code></td>
<td>Domain name within the cluster</td>
<td><code>cluster.local</code></td>
</tr>
<tr>
<td><code>podLabels</code></td>
<td>Nuxeo pod labels</td>
<td><code>{}</code></td>
</tr>
<tr>
<td><code>podAnnotations</code></td>
<td>Nuxeo pod annotations</td>
<td><code>{}</code></td>
</tr>
<tr>
<td><code>nodeSelector</code></td>
<td>Nuxeo node labels for pod assignment</td>
<td><code>{}</code></td>
</tr>
<tr>
<td><code>affinity</code></td>
<td>Nuxeo affinity for pod assignment</td>
<td><code>{}</code></td>
</tr>
<tr>
<td><code>tolerations</code></td>
<td>Nuxeo tolerations for pod assignment</td>
<td><code>[]</code></td>
</tr>
<tr>
<td><code>resources</code></td>
<td>Set Nuxeo container requests and limits for different resources like CPU or memory</td>
<td><code>{&quot;requests&quot;: {&quot;cpu&quot;: &quot;0.5&quot;, &quot;memory&quot;: &quot;2Gi&quot;}, &quot;limits&quot;: {&quot;memory&quot;: &quot;2Gi&quot;}}</code></td>
</tr>
<tr>
<td><code>service.labels</code></td>
<td>Nuxeo service labels</td>
<td><code>{}</code></td>
</tr>
<tr>
<td><code>service.annotations</code></td>
<td>Nuxeo service annotations</td>
<td><code>{}</code></td>
</tr>
<tr>
<td><code>service.type</code></td>
<td>Nuxeo service type</td>
<td><code>ClusterIP</code></td>
</tr>
<tr>
<td><code>service.externalPort</code></td>
<td>Nuxeo service port</td>
<td><code>80</code></td>
</tr>
<tr>
<td><code>service.internalPort</code></td>
<td>Nuxeo service target port</td>
<td><code>8080</code></td>
</tr>
<tr>
<td><code>service.protocol</code></td>
<td>Nuxeo service protocol</td>
<td><code>TCP</code></td>
</tr>
<tr>
<td><code>service.extraPorts</code></td>
<td>Nuxeo service extra ports</td>
<td><code>[]</code></td>
</tr>
<tr>
<td><code>extraContainerPorts</code></td>
<td>Nuxeo container extra ports</td>
<td><code>[]</code></td>
</tr>
<tr>
<td><code>probePath</code></td>
<td>Liveness, readiness and startup probe path</td>
<td><code>/nuxeo/runningstatus</code></td>
</tr>
<tr>
<td><code>livenessProbe.periodSeconds</code></td>
<td>Period seconds for livenessProbe</td>
<td><code>5</code></td>
</tr>
<tr>
<td><code>livenessProbe.successThreshold</code></td>
<td>Success threshold for livenessProbe</td>
<td><code>1</code></td>
</tr>
<tr>
<td><code>livenessProbe.timeoutSeconds</code></td>
<td>Timeout seconds for livenessProbe</td>
<td><code>10</code></td>
</tr>
<tr>
<td><code>livenessProbe.failureThreshold</code></td>
<td>Failure threshold for livenessProbe</td>
<td><code>12</code></td>
</tr>
<tr>
<td><code>readinessProbe.periodSeconds</code></td>
<td>Period seconds for readinessProbe</td>
<td><code>5</code></td>
</tr>
<tr>
<td><code>readinessProbe.successThreshold</code></td>
<td>Success threshold for readinessProbe</td>
<td><code>1</code></td>
</tr>
<tr>
<td><code>readinessProbe.timeoutSeconds</code></td>
<td>Timeout seconds for readinessProbe</td>
<td><code>10</code></td>
</tr>
<tr>
<td><code>readinessProbe.failureThreshold</code></td>
<td>Failure threshold for readinessProbe</td>
<td><code>3</code></td>
</tr>
<tr>
<td><code>startupProbe.initialDelaySeconds</code></td>
<td>Initial delay seconds for startupProbe</td>
<td><code>30</code></td>
</tr>
<tr>
<td><code>startupProbe.periodSeconds</code></td>
<td>Period seconds for startupProbe</td>
<td><code>5</code></td>
</tr>
<tr>
<td><code>startupProbe.successThreshold</code></td>
<td>Success threshold for startupProbe</td>
<td><code>1</code></td>
</tr>
<tr>
<td><code>startupProbe.timeoutSeconds</code></td>
<td>Timeout seconds for startupProbe</td>
<td><code>10</code></td>
</tr>
<tr>
<td><code>startupProbe.failureThreshold</code></td>
<td>Failure threshold for startupProbe</td>
<td><code>20</code></td>
</tr>
<tr>
<td><code>packages</code></td>
<td>Nuxeo packages to install at startup, separated by a space</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>clid</code></td>
<td>Nuxeo CLID, required for package installation</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>mongodb.enabled</code></td>
<td>Enable MongoDB backend for Nuxeo</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>mongodb.protocol</code></td>
<td>Protocol for MongoDB connection</td>
<td><code>mongodb</code></td>
</tr>
<tr>
<td><code>mongodb.host</code></td>
<td>Host for MongoDB connection</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>mongodb.port</code></td>
<td>Post for MongoDB connection</td>
<td><code>27017</code></td>
</tr>
<tr>
<td><code>mongodb.url</code></td>
<td>URL for MongoDB connection, overrides <code>host</code> and <code>port</code></td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>mongodb.auth.enabled</code></td>
<td>Enable MongoDB authentication</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>mongodb.auth.username</code></td>
<td>MongoDB authentication username</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>mongodb.auth.password</code></td>
<td>MongoDB authentication password</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>mongodb.auth.existingSecret</code></td>
<td>Existing secret with MongoDB credentials (keys: <code>mongodb-username</code>, <code>mongodb-password</code>), overrides <code>username</code> and <code>password</code></td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>mongodb.initContainer.repository</code></td>
<td>Image name for MongoDB connection init container</td>
<td><code>busybox</code></td>
</tr>
<tr>
<td><code>mongodb.initContainer.tag</code></td>
<td>Image tag for MongoDB connection init container</td>
<td><code>latest</code></td>
</tr>
<tr>
<td><code>mongodb.initContainer.imagePullPolicy</code></td>
<td>Image pull policy for MongoDB connection init container</td>
<td><code>IfNotPresent</code></td>
</tr>
<tr>
<td><code>postgresql.enabled</code></td>
<td>Enable PostgreSQL backend for Nuxeo</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>postgresql.host</code></td>
<td>Host for PostgreSQL connection</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>postgresql.port</code></td>
<td>Post for PostgreSQL connection</td>
<td><code>5432</code></td>
</tr>
<tr>
<td><code>postgresql.auth.username</code></td>
<td>PostgreSQL authentication username</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>postgresql.auth.password</code></td>
<td>PostgreSQL authentication password</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>postgresql.auth.existingSecret</code></td>
<td>Existing secret with PostgreSQL credentials (keys: <code>postgresql-username</code>, <code>postgresql-password</code>), overrides <code>username</code> and <code>password</code></td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>postgresql.initContainer.repository</code></td>
<td>Image name for PostgreSQL connection init container</td>
<td><code>busybox</code></td>
</tr>
<tr>
<td><code>postgresql.initContainer.tag</code></td>
<td>Image tag for PostgreSQL connection init container</td>
<td><code>latest</code></td>
</tr>
<tr>
<td><code>postgresql.initContainer.imagePullPolicy</code></td>
<td>Image pull policy for PostgreSQL connection init container</td>
<td><code>IfNotPresent</code></td>
</tr>
<tr>
<td><code>elasticsearch.enabled</code></td>
<td>Enable Elasticsearch for Nuxeo</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>elasticsearch.protocol</code></td>
<td>Protocol for Elasticsearch connection</td>
<td><code>http</code></td>
</tr>
<tr>
<td><code>elasticsearch.host</code></td>
<td>Host for Elasticsearch connection</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>elasticsearch.port</code></td>
<td>Post for Elasticsearch connection</td>
<td><code>9200</code></td>
</tr>
<tr>
<td><code>elasticsearch.clusterName</code></td>
<td>Elasticsearch cluster name</td>
<td><code>elasticsearch</code></td>
</tr>
<tr>
<td><code>elasticsearch.indexNumberOfReplicas</code></td>
<td>Elasticsearch number of replicas</td>
<td><code>0</code></td>
</tr>
<tr>
<td><code>elasticsearch.restClient.socketTimeoutMs</code></td>
<td>Elasticsearch REST client socket timeout in ms</td>
<td><code>300000</code></td>
</tr>
<tr>
<td><code>elasticsearch.restClient.connectionTimeoutMs</code></td>
<td>Elasticsearch REST client connection timeout in ms</td>
<td><code>300000</code></td>
</tr>
<tr>
<td><code>elasticsearch.auth.enabled</code></td>
<td>Enable Elasticsearch authentication</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>elasticsearch.auth.username</code></td>
<td>Elasticsearch authentication username</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>elasticsearch.auth.password</code></td>
<td>Elasticsearch authentication password</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>elasticsearch.auth.existingSecret</code></td>
<td>Existing secret with Elasticsearch credentials (keys: <code>elasticsearch-username</code>, <code>elasticsearch-password</code>), overrides <code>username</code> and <code>password</code></td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>elasticsearch.httpReadOnly.enabled</code></td>
<td>Enable Elasticsearch passthrough</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>elasticsearch.initContainer.repository</code></td>
<td>Image name for Elasticsearch connection init container</td>
<td><code>busybox</code></td>
</tr>
<tr>
<td><code>elasticsearch.initContainer.tag</code></td>
<td>Image tag for Elasticsearch connection init container</td>
<td><code>latest</code></td>
</tr>
<tr>
<td><code>elasticsearch.initContainer.imagePullPolicy</code></td>
<td>Image pull policy for Elasticsearch connection init container</td>
<td><code>IfNotPresent</code></td>
</tr>
<tr>
<td><code>kafka.enabled</code></td>
<td>Enable Kafka for Nuxeo</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>kafka.host</code></td>
<td>Host for Kafka connection</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>kafka.port</code></td>
<td>Post for Kafka connection</td>
<td><code>9092</code></td>
</tr>
<tr>
<td><code>kafka.auth.enabled</code></td>
<td>Enable SASL Kafka authentication</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>kafka.auth.username</code></td>
<td>Kafka SASL authentication username</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>kafka.auth.password</code></td>
<td>Kafka SASL authentication password</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>kafka.auth.existingSecret</code></td>
<td>Existing secret with Kafka credentials (keys: <code>kafka-username</code>, <code>kafka-password</code>), overrides <code>username</code> and <code>password</code></td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>kafka.initContainer.repository</code></td>
<td>Image name for Kafka connection init container</td>
<td><code>busybox</code></td>
</tr>
<tr>
<td><code>kafka.initContainer.tag</code></td>
<td>Image tag for Kafka connection init container</td>
<td><code>latest</code></td>
</tr>
<tr>
<td><code>kafka.initContainer.imagePullPolicy</code></td>
<td>Image pull policy for Kafka connection init container</td>
<td><code>IfNotPresent</code></td>
</tr>
<tr>
<td><code>redis.enabled</code></td>
<td>Enable redis for Nuxeo</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>initContainers</code></td>
<td>Extra init containers for Nuxeo deployment</td>
<td><code>[]</code></td>
</tr>
<tr>
<td><code>googleCloudStorage.enabled</code></td>
<td>Enable Google Cloud Storage for Nuxeo</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>googleCloudStorage.auth.projectId</code></td>
<td>Google Cloud Storage project ID</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>googleCloudStorage.auth.credentials</code></td>
<td>Google Cloud Storage credentials</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>googleCloudStorage.auth.existingSecret</code></td>
<td>Existing secret with Google Cloud Storage credentials (keys: <code>gcs-project-id</code>, <code>gcs-credentials</code>), overrides <code>projectId</code> and <code>credentials</code></td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>googleCloudStorage.bucket</code></td>
<td>Google Cloud Storage bucket name</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>googleCloudStorage.bucketPrefix</code></td>
<td>Google Cloud Storage bucket prefix, needs to end with <code>/</code></td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>amazonS3.enabled</code></td>
<td>Enable Amazon S3 for Nuxeo</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>amazonS3.auth.accessKeyId</code></td>
<td>Amazon S3 access key ID</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>amazonS3.auth.secretKey</code></td>
<td>Amazon S3 secret key</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>amazonS3.auth.existingSecret</code></td>
<td>Existing secret with Amazon S3 credentials (keys: <code>amazon-s3-access-key-id</code>, <code>amazon-s3-secret-key</code>), overrides <code>accessKeyId</code> and <code>secretKey</code></td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>amazonS3.region</code></td>
<td>Amazon S3 region</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>amazonS3.bucket</code></td>
<td>Amazon S3 bucket name</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>amazonS3.bucketPrefix</code></td>
<td>Amazon S3 bucket prefix, needs to end with <code>/</code></td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>serviceAccount.create</code></td>
<td>Enable creation of a service account for Nuxeo deployment</td>
<td><code>true</code></td>
</tr>
<tr>
<td><code>serviceAccount.annotations</code></td>
<td>Nuxeo service account annotations</td>
<td><code>{}</code></td>
</tr>
<tr>
<td><code>serviceAccount.name</code></td>
<td>Default Nuxeo service account name</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>persistentVolumeStorage.enabled</code></td>
<td>Enable persistent volume storage for Nuxeo binaries</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>persistentVolumeStorage.storageClass</code></td>
<td>Nuxeo binaries persistent volume storage class</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>persistentVolumeStorage.accessModes</code></td>
<td>Nuxeo binaries persistent volume access modes</td>
<td><code>[&quot;ReadWriteOnce&quot;]</code></td>
</tr>
<tr>
<td><code>persistentVolumeStorage.size</code></td>
<td>Nuxeo binaries persistent volume size</td>
<td><code>2Gi</code></td>
</tr>
<tr>
<td><code>persistentVolumeStorage.annotations</code></td>
<td>Nuxeo binaries persistent volume annotations</td>
<td><code>{}</code></td>
</tr>
<tr>
<td><code>persistentVolumeStorage.labels</code></td>
<td>Nuxeo binaries persistent volume labels</td>
<td><code>{}</code></td>
</tr>
<tr>
<td><code>ingress.enabled</code></td>
<td>Enable Ingress for Nuxeo</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>ingress.className</code></td>
<td>Nuxeo Ingress class name</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>ingress.annotations</code></td>
<td>Nuxeo Ingress annotations</td>
<td><code>{}</code></td>
</tr>
<tr>
<td><code>ingress.labels</code></td>
<td>Nuxeo Ingress labels</td>
<td><code>{}</code></td>
</tr>
<tr>
<td><code>ingress.hostname</code></td>
<td>Nuxeo Ingress host</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>ingress.path</code></td>
<td>Nuxeo Ingress path</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>ingress.tls</code></td>
<td>Nuxeo Ingress TLS configuration</td>
<td><code>[]</code></td>
</tr>
<tr>
<td><code>logs.persistence.enabled</code></td>
<td>Enable persistent volume storage for Nuxeo logs</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>logs.persistence.storageClass</code></td>
<td>Nuxeo logs persistent volume storage class</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>logs.persistence.accessModes</code></td>
<td>Nuxeo logs persistent volume access modes</td>
<td><code>[&quot;ReadWriteOnce&quot;]</code></td>
</tr>
<tr>
<td><code>logs.persistence.size</code></td>
<td>Nuxeo logs persistent volume size</td>
<td><code>2Gi</code></td>
</tr>
<tr>
<td><code>logs.persistence.annotations</code></td>
<td>Nuxeo logs persistent volume annotations</td>
<td><code>{}</code></td>
</tr>
<tr>
<td><code>logs.persistence.labels</code></td>
<td>Nuxeo logs persistent volume labels</td>
<td><code>{}</code></td>
</tr>
<tr>
<td><code>customProperties</code></td>
<td>Custom properties to be appended to <code>nuxeo.conf`</code></td>
<td><code>{}</code></td>
</tr>
<tr>
<td><code>customEnvs</code></td>
<td>Custom environment variables for Nuxeo container(s)</td>
<td><code>[]</code></td>
</tr>
<tr>
<td><code>customEnvsFrom</code></td>
<td>Custom environment variables for Nuxeo container(s), loaded from a ConfigMap or Secret</td>
<td><code>[]</code></td>
</tr>
<tr>
<td><code>metrics.enabled</code></td>
<td>Enable Nuxeo global metrics</td>
<td><code>true</code></td>
</tr>
<tr>
<td><code>metrics.streams.enabled</code></td>
<td>Enable stream metrics reporter for Nuxeo Stream introspection</td>
<td><code>true</code></td>
</tr>
<tr>
<td><code>metrics.stackDriver.enabled</code></td>
<td>Enable Google Stackdriver metrics reporter</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>metrics.stackDriver.gcpProjectId</code></td>
<td>Google Stackdriver metrics project ID</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>metrics.stackDriver.tracing.enabled</code></td>
<td>Enable Google Stackdriver tracing system</td>
<td><code>false</code></td>
</tr>
<tr>
<td><code>metrics.stackDriver.tracing.timeout</code></td>
<td>Google Stackdriver tracing timeout</td>
<td><code>&quot;&quot;</code></td>
</tr>
<tr>
<td><code>extraContainers</code></td>
<td>Extra containers for Nuxeo deployment</td>
<td><code>[]</code></td>
</tr>
<tr>
<td><code>extraVolumeMounts</code></td>
<td>Extra volume mounts for Nuxeo pod(s)</td>
<td><code>[]</code></td>
</tr>
<tr>
<td><code>extraVolumes</code></td>
<td>Extra volumes for Nuxeo deployment</td>
<td><code>[]</code></td>
</tr>
<tr>
<td><code>extraStringSecrets</code></td>
<td>Extra Opaque secrets to deploy, using non base64-encoded strings (<code>stringData</code> field)</td>
<td><code>{}</code></td>
</tr>
<tr>
<td><code>extraSecrets</code></td>
<td>Extra Opaque secrets to deploy, using base64-encoded strings (<code>data</code> field)</td>
<td><code>{}</code></td>
</tr>
<tr>
<td><code>podSecurityContext.fsGroup</code></td>
<td>Group ID for the volumes of the Nuxeo pod(s)</td>
<td><code>1000</code></td>
</tr>
<tr>
<td><code>containerSecurityContext</code></td>
<td>Security context for Nuxeo container(s)</td>
<td><code>{}</code></td>
</tr>
<tr>
<td><code>podDisruptionBudget.minAvailable</code></td>
<td>Minimum number of Nuxeo pods that must be available during a disruption</td>
<td><code>nil</code></td>
</tr>
<tr>
<td><code>podDisruptionBudget.maxUnavailable</code></td>
<td>Maximum number of pods that can be unavailable during a disruption</td>
<td><code>nil</code></td>
</tr>
</tbody>
</table>
