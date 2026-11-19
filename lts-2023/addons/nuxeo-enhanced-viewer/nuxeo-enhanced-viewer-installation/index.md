---
"ft:title": "Installation and Configuration"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-enhanced-viewer-installation_index"
---
<!-- source: nxdoc\2023\nuxeo-enhanced-viewer-installation\index.html -->

## Presentation

The Nuxeo Enhanced Viewer is provided by the integration of the ARender software which is to deploy separately from Nuxeo, and the [Nuxeo Enhanced Viewer Addon](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-arender).

!!! Caution
    **Private packages:** You should contact your Nuxeo Administrator or Nuxeo sales representative to get access to these packages.


The ARender software is extended by Nuxeo to integrate the addon and configurations/customizations. The addon adds to the Previewer the capability to communicate with the Nuxeo REST API, and mostly leverages the [comment & annotation endpoints](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_comments_index).

The ARender software is provided through 5 Docker images to pull from our Docker registry `docker-arender.packages.nuxeo.com`:

- `nuxeo/arender-document-converter`
- `nuxeo/arender-document-renderer`
- `nuxeo/arender-document-service-broker`
- `nuxeo/arender-document-text-handler`
- `nuxeo/arender-ui`

NEV Architecture and communication between services:

![NEV - Architecture 2.x](../images/2370d315-4a7d-4e06-a25b-1f30085f55fd.png)

The user is authenticated in ARender with an [OAuth2 Authorization Grant Flow](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_using-oauth2_index) against Nuxeo.

!!! Caution
    **deployment:** In order to make the integration work on modern browsers, Nuxeo and NEV must be deployed under sibling domains, for instance `nuxeo.domain.org` and `nev.domain.org`. This is due to the OAuth2 challenge which occurs in an iframe, as the ARender UI is integrated in Nuxeo Web UI within an iframe.


## Nuxeo Configuration

You need to configure the ARender Previewer URL, and an OAuth2 client in `nuxeo.conf`:

```
arender.server.previewer.host=https://arender-previewer-url
nuxeo.arender.oauth2.client.create=true
nuxeo.arender.oauth2.client.id=arender
nuxeo.arender.oauth2.client.secret=OAUTH2_SECRET
nuxeo.arender.oauth2.client.redirectURI=/login/oauth2/code/nuxeo
```

The `OAUTH2_SECRET` has to be replaced, there's no constraint on it.

## ARender Configuration

The preferred way to run NEV services is to use Kubernetes and Helm 3 as they provide interesting features such as auto-scaling and high availability.

### Kubernetes

#### Deployment

!!! Caution
    **Private services:** You should contact your Nuxeo Administrator or your Nuxeo sales representative to get access to these services.


!!! Tip
    **PVC requirement:** The NEV stack needs a ReadWriteMany PVC to share blobs.


Nuxeo provides the Nuxeo Enhanced Viewer Helm Chart to ease the deployment. The NEV Helm Chart leverages, as a dependency, the ARender Helm Chart whose documentation can be found [here](https://docs.arender.io/install/kubernetes/).

You first need to add the Nuxeo ARender Helm Chart repository:

```
helm repo add nuxeo-arender https://packages.nuxeo.com/repository/helm-arender --username <PACKAGES_USERNAME> --password <PACKAGES_PASSWORD>
helm repo update
```

You need to have several Kubernetes Secrets present in the namespace where the NEV stack will be deployed. You can find below the list of these required Kubernetes Secrets with a name example:

- `docker-arender-packages-nuxeo-pull-secret`: a *kubernetes.io/dockerconfigjson* secret holding the credentials to pull NEV Docker images from packages.nuxeo.com
- `kubernetes-cluster-tls`: a *kubernetes.io/tls* secret holding the TLS private key and certificate to secure NEV viewer public access
- `nuxeo-enhanced-viewer-oauth2`: an *Opaque* secret holding the OAuth2 secret configured on Nuxeo side to allow users to authenticate against NEV viewer

You can create the `nuxeo-enhanced-viewer-oauth2` with the command below:

```
kubectl create secret generic nuxeo-enhanced-viewer-oauth2 \
  --from-literal=ARENDERSRV_NUXEO_SERVER_ARENDER_SECRET=OAUTH2_SECRET
```

You can now prepare a `values.yaml` file containing the parameter to deploy the NEV stack, you can find an example below:

```
global:
  arenderVersion: "2.1.4"
  imagePullSecrets:
  - name: docker-arender-packages-nuxeo-pull-secret

arender:
  viewer:
    nuxeo:
      server:
        url: https://nuxeo.somedomain.com
      oauth2:
        secretKey: nuxeo-enhanced-viewer-oauth2
    ingress:
      enabled: true
      hosts:
      - host: nev.somedomain.com
      tls:
      - secretName: kubernetes-cluster-tls
        hosts:
        - nev.somedomain.com
```

Finally, you can deploy the NEV stack:

```
helm install <RELEASE_NAME> nuxeo-arender/nuxeo-enhanced-viewer -f values.yaml
```

After a few minutes you should see running Pods in your namespace.

#### High Availability & Autoscale

The whole stack can be deployed in an High Availability way, the NEV software uses [Hazelcast](https://hazelcast.com/) to bring this feature. This allows to share states between services such as HTTP sessions, OAuth2 tokens, convertion statuses...

The Helm Chart also allows to enable Autoscaling for each services.

To enable these features you just need to add the parameters below to your `values.yaml`:

```
arender:
  rendition:
    broker:
      replicaCount: 2
      autoscale:
        enabled: true
        maxReplicas: 5

    converter:
      replicaCount: 2
      autoscale:
        enabled: true
        maxReplicas: 5

    handler:
      replicaCount: 2
      autoscale:
        enabled: true
        maxReplicas: 5

    renderer:
      replicaCount: 2
      autoscale:
        enabled: true
        maxReplicas: 5

  viewer:
    replicaCount: 2
    autoscale:
      enabled: true
      maxReplicas: 5
```

#### Helm Chart Values

The NEV Helm Chart supports the same values than the ARender Helm Chart, you just need to prefix them with `arender.`.

The following table lists some of the configurable parameters for the NEV Helm Chart:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Key</th>
<th>Type</th>
<th>Default</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>global.arenderVersion</td>
<td>string</td>
<td>2.1.3</td>
<td>The NEV version to deploy</td>
</tr>
<tr>
<td>global.imagePullSecrets</td>
<td>list of object with name key</td>
<td>[]</td>
<td>The pull secrets used to pull NEV Docker images</td>
</tr>
<tr>
<td>arender.rendition.sharedTmpFolder.storage.className</td>
<td>string</td>
<td>&quot;&quot;</td>
<td>The className to use for the shared PVC, it must supports RWX</td>
</tr>
<tr>
<td>arender.rendition.sharedTmpFolder.storage.size</td>
<td>string</td>
<td>&quot;50Gi&quot;</td>
<td>The size of the shared PVC</td>
</tr>
<tr>
<td>arender.rendition.broker.replicaCount</td>
<td>int</td>
<td>1</td>
<td>Specify the number of broker replicas, if &gt; 1 it allow the broker to work in HA mode.</td>
</tr>
<tr>
<td>arender.rendition.broker.autoscale.enabled</td>
<td>boolean</td>
<td>false</td>
<td>Enable the autoscale Kubernetes feature on the broker</td>
</tr>
<tr>
<td>arender.rendition.broker.autoscale.maxReplicas</td>
<td>int</td>
<td>3</td>
<td>Specify the maximum number of broker replicas</td>
</tr>
<tr>
<td>arender.rendition.broker.autoscale.cpuLimit</td>
<td>int</td>
<td>80</td>
<td>Specify the cpu limit which will trigger a replica deployment</td>
</tr>
<tr>
<td>arender.rendition.converter.replicaCount</td>
<td>int</td>
<td>1</td>
<td>Specify the number of converter replicas, if &gt; 1 it allow the converter to work in HA mode.</td>
</tr>
<tr>
<td>arender.rendition.converter.autoscale.enabled</td>
<td>boolean</td>
<td>false</td>
<td>Enable the autoscale Kubernetes feature on the converter</td>
</tr>
<tr>
<td>arender.rendition.converter.autoscale.maxReplicas</td>
<td>int</td>
<td>3</td>
<td>Specify the maximum number of converter replicas</td>
</tr>
<tr>
<td>arender.rendition.converter.autoscale.cpuLimit</td>
<td>int</td>
<td>80</td>
<td>Specify the cpu limit which will trigger a replica deployment</td>
</tr>
<tr>
<td>arender.rendition.handler.replicaCount</td>
<td>int</td>
<td>1</td>
<td>Specify the number of handler replicas, if &gt; 1 it allow the handler to work in HA mode.</td>
</tr>
<tr>
<td>arender.rendition.handler.autoscale.enabled</td>
<td>boolean</td>
<td>false</td>
<td>Enable the autoscale Kubernetes feature on the handler</td>
</tr>
<tr>
<td>arender.rendition.handler.autoscale.maxReplicas</td>
<td>int</td>
<td>3</td>
<td>Specify the maximum number of handler replicas</td>
</tr>
<tr>
<td>arender.rendition.handler.autoscale.cpuLimit</td>
<td>int</td>
<td>80</td>
<td>Specify the cpu limit which will trigger a replica deployment</td>
</tr>
<tr>
<td>arender.rendition.renderer.replicaCount</td>
<td>int</td>
<td>1</td>
<td>Specify the number of renderer replicas, if &gt; 1 it allow the renderer to work in HA mode.</td>
</tr>
<tr>
<td>arender.rendition.renderer.autoscale.enabled</td>
<td>boolean</td>
<td>false</td>
<td>Enable the autoscale Kubernetes feature on the renderer</td>
</tr>
<tr>
<td>arender.rendition.renderer.autoscale.maxReplicas</td>
<td>int</td>
<td>3</td>
<td>Specify the maximum number of renderer replicas</td>
</tr>
<tr>
<td>arender.rendition.renderer.autoscale.cpuLimit</td>
<td>int</td>
<td>80</td>
<td>Specify the cpu limit which will trigger a replica deployment</td>
</tr>
<tr>
<td>arender.viewer.replicaCount</td>
<td>int</td>
<td>1</td>
<td>Specify the number of viewer replicas, if &gt; 1 it allow the viewer to work in HA mode.</td>
</tr>
<tr>
<td>arender.viewer.autoscale.enabled</td>
<td>boolean</td>
<td>false</td>
<td>Enable the autoscale Kubernetes feature on the viewer</td>
</tr>
<tr>
<td>arender.viewer.autoscale.maxReplicas</td>
<td>int</td>
<td>1</td>
<td>Specify the maximum number of viewer replicas</td>
</tr>
<tr>
<td>arender.viewer.autoscale.cpuLimit</td>
<td>int</td>
<td>100</td>
<td>Specify the cpu limit which will trigger a replica deployment</td>
</tr>
<tr>
<td>arender.viewer.nuxeo.server.url</td>
<td>string</td>
<td>&quot;&quot;</td>
<td>Specify the Nuxeo server URL</td>
</tr>
<tr>
<td>arender.viewer.nuxeo.oauth2.secretValue</td>
<td>string</td>
<td>&quot;&quot;</td>
<td>Specify the Nuxeo OAuth2 secret value, this will create a Kubernetes Secret</td>
</tr>
<tr>
<td>arender.viewer.nuxeo.oauth2.secretKey</td>
<td>string</td>
<td>&quot;&lt;viewer.fullname&gt;-nuxeo-oauth2&quot;</td>
<td>Specify an existing Kubernetes secret containing the Nuxeo OAuth2 secret, the value should be set with the <code>ARENDERSRV_NUXEO_SERVER_ARENDER_SECRET</code> key in the secret</td>
</tr>
<tr>
<td>arender.viewer.ingress.enabled</td>
<td>boolean</td>
<td>false</td>
<td>Enable Ingress on the viewer</td>
</tr>
<tr>
<td>arender.viewer.ingress.hosts</td>
<td>list</td>
<td>[]</td>
<td>Specify the host to route trafic to viewer, the list should contain object with a <code>host</code> key and an optional <code>paths</code> key</td>
</tr>
<tr>
<td>arender.viewer.ingress.tls</td>
<td>list</td>
<td>[]</td>
<td>Specify the Ingress tls configuration, the list should contain object with a <code>secretName</code> key and a <code>hosts</code> key</td>
</tr>
</tbody>
</table>

### Kubernetes-less

It is possible to run the NEV services without Kubernetes, you will need to run the 5 Docker images and provide them configuration for the inter-services communication, and a shared volume.

#### Rendition

The shared volume has to be mounted inside each rendition containers (the `nuxeo/arender-document-converter`, `nuxeo/arender-document-renderer`, `nuxeo/arender-document-service-broker` and `nuxeo/arender-document-text-handler`) at the `/arender/tmp` location.

##### Document Converter

The document converter should be accessible on the port `19999`.

The document converter needs to communicate with the document service broker.

The environment variables below must be configured:

```
DCV_APP_EUREKA_HOSTNAME: BROKER_HOSTNAME # to replace
DCV_APP_EUREKA_SERVER_PORT: 8761
DCV_EUREKA_INSTANCE_METADATA.MAP_HOST.NAME: CONVERTER_HOSTNAME # to replace
JAVA_OPTS: -Dsun.net.inetaddr.ttl=0 -XX:InitialRAMPercentage=50.0 -XX:MaxRAMPercentage=50.0 -Djdk.tls.client.protocols=TLSv1.2
```

##### Document Renderer

The document renderer should be accessible on the port `9091`.

The document renderer needs to communicate with the document service broker.

The environment variables below must be configured:

```
DRN_APP_EUREKA_HOSTNAME: BROKER_HOSTNAME # to replace
DRN_APP_EUREKA_SERVER_PORT: 8761
DRN_EUREKA_INSTANCE_METADATA.MAP_HOST.NAME: RENDERER_HOSTNAME # to replace
JAVA_OPTS: -Dsun.net.inetaddr.ttl=0 -XX:InitialRAMPercentage=50.0 -XX:MaxRAMPercentage=50.0 -Djdk.tls.client.protocols=TLSv1.2
```

##### Document Service Broker

The document service broker should be accessible on the port `8761`.

The document service broker needs to communicate with the document converter, the document renderer, and the document text handler.

The environment variables below must be configured:

```
DSB_KUBEPROVIDER_KUBE.HOSTS_${CONVERTER_HOSTNAME}: 19999 # the ${CONVERTER_HOSTNAME} is to replaced by the converter hostname
DSB_KUBEPROVIDER_KUBE.HOSTS_${RENDERER_HOSTNAME}: 9091 # the ${RENDERER_HOSTNAME} is to replaced by the renderer hostname
DSB_KUBEPROVIDER_KUBE.HOSTS_${TEXT_HANDLER_HOSTNAME}: 8899 # the ${TEXT_HANDLER_HOSTNAME} is to replaced by the text handler hostname
JAVA_OPTS: -Dsun.net.inetaddr.ttl=0 -XX:InitialRAMPercentage=50.0 -XX:MaxRAMPercentage=70.0 -Djdk.tls.client.protocols=TLSv1.2
```

##### Document Text Handler

The document text handler should be accessible on the port `8899`.

The document text handler needs to communicate with the document service broker.

The environment variables below must be configured:

```
DTH_APP_EUREKA_HOSTNAME: BROKER_HOSTNAME # to replace
DTH_APP_EUREKA_SERVER_PORT: 8761
DTH_EUREKA_INSTANCE_METADATA.MAP_HOST.NAME: TEXT_HANDLER_HOSTNAME # to replace
JAVA_OPTS: -Dsun.net.inetaddr.ttl=0 -XX:InitialRAMPercentage=50.0 -XX:MaxRAMPercentage=70.0 -Djdk.tls.client.protocols=TLSv1.2
```

#### Viewer

The viewer is the only one which should be accessible publicly as the user will browse to it. The application is running on the port `8080`, a proxy with TLS configuration should be set up in front of it, the `Forwarded` or `X-Forwarded-*` headers must be configured on the proxy.

The viewer needs to communicate with the document service broker and Nuxeo.

The environment variables below must be configured:

```
# required values
ARENDERSRV_ARENDER_SERVER_RENDITION_HOSTS: http://BROKER_HOSTNAME:8761/ # to replace
ARENDERSRV_NUXEO_SERVER_URL: https://nuxeo-url # to replace
ARENDERSRV_NUXEO_SERVER_ARENDER_SECRET: OAUTH2_SECRET # Same than the one in nuxeo.conf
# optional values
ARENDERSRV_NUXEO_SERVER_CONTEXT_PATH: /nuxeo
ARENDERSRV_NUXEO_CLIENT_TIMEOUT: "30" # seconds
ARENDERSRV_NUXEO_CLIENT_POOL_MAX_IDLE_CONNECTIONS: "200"
ARENDERSRV_NUXEO_CLIENT_POOL_KEEP_ALIVE_DURATION: "900" # seconds
```

To setup High Availability on the previewer, you need to configure a DNS record resolving all your previewer hostnames.

Then you need to configure the environment variables below:

```
ARENDERSRV_NUXEO_OAUTH2_STORAGE_BACKEND: hazelcast
ARENDERSRV_NUXEO_OAUTH2_STORAGE_HAZELCAST_SERVICE_DNS: dns-resolving-previewers
```

## ARender Customization

You can customize the ARender Previewer interface to fit specific UI and UX needs.

Examples of possible configurations:

- Add or remove buttons from the ARender interface,
- Modify ARender behaviors on specific user actions (like entering a comment when the user clicks on "Enter"),
- Reference a new theme (by creating your custom CSS file),
- etc.

<img src="../images/a26f7eaf-e268-443f-be33-2c88542e2a13.png" alt="arender-customized.png" width="600">

The UI customization is done through two files to put in the `/docker-entrypoint-init.d` directory inside the Previewer container.

- `arender.css` to customize the style
- `arender.properties` to customize the behavior

Please follow the [ARender Configuration Guide](https://docs.arender.io/guides/configurations/web-ui/) for more information about available properties and style.

!!! Tip
    **Properties as environment variables:** UI properties can also be customized through environment variables. You need to capitalize all letters in the key, and to replace `.` by `_`, and prefix it with `ARENDER_`.<br> For instance, `topPanel.widgets.beanNames` will become `ARENDER_TOPPANEL_WIDGETS_BEANNAMES`.
