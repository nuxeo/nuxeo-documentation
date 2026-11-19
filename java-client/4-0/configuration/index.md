---
"ft:title": "Concepts & Configuration"
"ft:originId": "nuxeo_client-java_4.0_configuration_index"
---
<!-- source: client-java\4.0\configuration\index.html -->

## Concepts

Nuxeo Java Client uses several libraries:

- [Retrofit](https://square.github.io/retrofit/) and [OkHttp](https://square.github.io/okhttp/) to perform HTTP requests.
- [Jackson](https://github.com/FasterXML/jackson) to serialize/deserialize requests/responses
- [Guava](https://github.com/google/guava) to cache responses (optional)

The basic flow when you perform a request to Nuxeo Server from Nuxeo Java Client looks like this: <!-- ![Java Client Request flow](https://doc.nuxeo.com/client-java/4.0/configuration/nx_asset:/13f368cc-2faf-43b7-b011-c619b9594977) -->

To ease usage and configuration of client we added several notions/objects.

### Builder

Builder is the entry point of Nuxeo Java Client. It is used to create the client, validate the needed configuration and test connection to Nuxeo Server. After calling `Builder#connect()`, you'll get a working `NuxeoClient` owning the current user used for further requests.

### NuxeoClient

NuxeoClient is the base client's class. It allows to get managers and to perform arbitrary HTTP request with client configuration. It also owns the cache, the converter factory, the server version and the current user performing requests.

Managers are created each time you get them, we're gonna see why in configuration isolation section.

Cache is given to NuxeoClient during creation with `Builder#cache(NuxeoResponseCache)`.

Converter factory is created during `Builder` instantiation.

The server version is fetched from Nuxeo Server in a lazy way. Client will get this information by requesting `$URL/json/cmis`.

Current user is retrieved during `Builder#connect()`.

### Managers

Managers own a set of Nuxeo Server API, for example `UserManager` manager owns API to handle user and group. Every manager offers a sync and an async version for each API, the async version leverages `Callback` Retrofit class.

Under the hood, they hold the bridge between Nuxeo Java Client API and Retrofit API.

### Objects

Every sent/received object in Nuxeo Java Client extends one of these types:

- `Entity` for objects without connectivity needs
- `ConnectableEntity` for objects with connectivity needs

They both offer a `getEntityType` method and handle `entity-type` read/write in JSON (used for serialization/deserialization needs).

There're other types for object consume/produce by the client:

- `Connectable` interface for objects with connectivity needs or holding sub objects with connectivity needs
- `Entities` class for objects holding a list of entities
- `PaginableEntity` class for objects with pagination capabilities

**Let's see each type in detail:**

- `Entity` is a basic java class with entity type capabilities.
- `ConnectableEntity` has the entity type capabilities, implement `Connectable` interface and provide access to client and Retrofit API objects (in order to execute requests). A connectable entity is able to execute requests if object is handle by client. For example, `Document` is a connectable entity, which gives convenient methods:

        Document root = nuxeoClient.repository().fetchDocumentRoot();
        // here we leverage ConnectableEntity's capabilities
        Documents children = root.fetchChildren();

- `Connectable` interface is mainly used to handle connectable entity. Every class implementing this interface and returned by the client will receive a call to `reconnectWith(NuxeoClient)` after post treatments. This allows to give client to connectable entity, to reconnect children in collection objects (such as Documents, Users, ...).
- `Entities` is an entity with some useful API to handle container such as directories, tasks, workflows, comments...
- `PaginableEntity` is an entity with extra fields for pagination information (such as totalSize, pageIndex, pageCount, isNextPageAvailable, ...). This is mainly used for documents on query API for instance.

### Constants

Nuxeo Java Client uses some constants internally, we make some of them free to use:

- `ConstantsV1` owning default values for Nuxeo REST API v1
- `HttpHeaders` owning HTTP headers for Nuxeo REST API usage
- `MediaTypes` owning common media types
- `Operations` owning common Nuxeo operation ids

### Marshalling

All serialization/deserialization are made by `NuxeoRequestConverter`/`NuxeoResponseConverter` leveraging Jackson. They are managed by Retrofit and created for each request/response.

Serialization is pretty simple and use Jackson marshalling capabilities.

Deserialization first checks if the return type is given by Retrofit, if so we unmarshall response with this type. If not, we read `entity-type` field in the response, get type from registered types and finally unmarshall response. You can register your own entity types with `Builder#registerEntity(String, Class<?>)`.

### Cache

Nuxeo Java Client offers a built-in cache mechanism relying on `NuxeoResponseCache` interface. We provide one implementation based on Guava in `nuxeo-java-client-cache` artifact.

Only GET requests are cached.

You can clean the cache with `NuxeoClient#refreshCache`.

## Configuration

Depending on configuration type, you can configure your clients at different moment:

- during creation with `Builder`
- during use with `NuxeoClient`
- during use with managers - access specific manager configuration

The three kinds of configuration holders all have the common part of configuration.

Builder owns connection, authentication, cache, serialization and common configuration because they are not supposed to change during client life.

NuxeoClient owns only common configuration.

Managers own common and specific configuration, for instance, `Operation` owns the `voidOperation` configuration besides common ones.

### Configuration Isolation

The manager configuration is isolated from the client one.

This means that each configuration made on a manager belongs to this manager instance. For instance:

```
Repository repository1 = client.repository().schemas("*");
Repository repository2 = client.repository().schemas("dc");

// document containing all schemas
Document doc1 = repository1.fetchDocumentRoot();
// document containing only dublincore
Document doc2 = repository2.fetchDocumentRoot();
```

### Common Configuration

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Method</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>timeout(long)</td>
<td>Configure connect, read and write timeout, unit is seconds</td>
</tr>
<tr>
<td>connectTimeout(long)</td>
<td>Configure connect timeout, unit is seconds</td>
</tr>
<tr>
<td>readTimeout(long)</td>
<td>Configure read timeout, unit is seconds</td>
</tr>
<tr>
<td>writeTimeout(long)</td>
<td>Configure write timeout, unit is seconds</td>
</tr>
<tr>
<td>retryOnConnectionFailure(boolean)</td>
<td>Configure to retry or not when a connectivity problem is encountered</td>
</tr>
<tr>
<td>header(String, boolean)</td>
<td>Replace header of a given name with given value</td>
</tr>
<tr>
<td>header(String, int, int...)</td>
<td>Replace header of a given name with given values</td>
</tr>
<tr>
<td>header(boolean, String, int, int...)</td>
<td>Replace or append header of a given name with given values</td>
</tr>
<tr>
<td>header(String, Serializable, Serializable...)</td>
<td>Replace header of a given name with given values</td>
</tr>
<tr>
<td>header(boolean, String, Serializable, Serializable...)</td>
<td>Replace or append header of a given name with given values</td>
</tr>
<tr>
<td>header(String, String, String...)</td>
<td>Replace header of a given name with given values</td>
</tr>
<tr>
<td>header(boolean, String, String, String...)</td>
<td>Replace or append header of a given name with given values</td>
</tr>
<tr>
<td>transactionTimeout(long)</td>
<td>Configure transaction timeout on Nuxeo Server</td>
</tr>
<tr>
<td>enrichers(boolean, String, String, String...)</td>
<td>Replace or append enricher of given type with given values</td>
</tr>
<tr>
<td>enrichers(String, String, String...)</td>
<td>Replace enricher of given type with given values</td>
</tr>
<tr>
<td>enrichersForDocument(String, String...)</td>
<td>Replace enricher for document with given values</td>
</tr>
<tr>
<td>fetchProperties(boolean, String, String, String...)</td>
<td>Replace or append fetch properties of given type with given values</td>
</tr>
<tr>
<td>fetchProperties(String, String, String...)</td>
<td>Replace fetch properties of given type with given values</td>
</tr>
<tr>
<td>fetchPropertiesForDocument(String, String...)</td>
<td>Replace fetch properties for document with given values</td>
</tr>
<tr>
<td>fetchPropertiesForGroup(String, String...)</td>
<td>Replace fetch properties for group with given values</td>
</tr>
<tr>
<td>depth(String)</td>
<td>Replace the depth header with given value, possible values are <code>root</code>, <code>children</code> and <code>max</code></td>
</tr>
<tr>
<td>version(String)</td>
<td>Replace the set versioning option header with given value</td>
</tr>
<tr>
<td>schemas(boolean, String, String...)</td>
<td>Replace or append schemas to fetch with given values, <code>*</code> is allowed to fetch them all</td>
</tr>
<tr>
<td>schemas(String, String...)</td>
<td>Replace schemas to fetch with given values, <code>*</code> is allowed to fetch them all</td>
</tr>
</tbody>
</table>

### Builder Configuration

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Method</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>authentication(String, String)</td>
<td>Configure basic authentication with user/password</td>
</tr>
<tr>
<td>authentication(Interceptor)</td>
<td>Configure another kind of authentication</td>
</tr>
<tr>
<td>cache(NuxeoResponseCache)</td>
<td>Configure a cache for client</td>
</tr>
<tr>
<td>connectionPool(ConnectionPool)</td>
<td>Configure the OkHttp ConnectionPool</td>
</tr>
<tr>
<td>interceptor(Interceptor)</td>
<td>Add a new OkHttp interceptor</td>
</tr>
<tr>
<td>proxy(Proxy)</td>
<td>Configure the OkHttp Proxy</td>
</tr>
<tr>
<td>proxyAuthenticator(Authenticator)</td>
<td>Configure the OkHttp proxy Authenticator</td>
</tr>
<tr>
<td>proxySelector(ProxySelector)</td>
<td>Configure the OkHttp ProxySelector</td>
</tr>
<tr>
<td>registerEntity(String, Class&lt;?&gt;)</td>
<td>Register a new entity type in client marshalling system</td>
</tr>
<tr>
<td>url(String)</td>
<td>The Nuxeo Server URL</td>
</tr>
</tbody>
</table>

You must configure authentication and URL at least.

### Managers Configuration

#### Operation

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Method</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>voidOperation()</td>
<td>Set void operation header for next operation calls on this manager</td>
</tr>
</tbody>
</table>

#### Examples

Basic example on client:

```
NuxeoClient client = client.schemas("*")
                           .connectTimeout(30)
                           .readTimeout(60)
                           .header(HttpHeaders.NX_ES_SYNC, true)
                           // same effect than transactionTimeout(long)
                           .header(HttpHeaders.NUXEO_TX_TIMEOUT, 300)
                           .header("source", "FROM_JAVA_CLIENT");
```

Example on repository manager, configuration will affect only this repository instance:

```
Repository repository = client.repository()
                              .enrichersForDocument("thumbnail", "breadcrumb")
                              .fetchPropertiesForDocument("dc:creator");
Document doc = repository.fetchDocumentByPath("/default-domain");
User creator = doc.getPropertyValue("dc:creator"); // we get an User object because of fetchProperties
Documents breadcrumb = doc.getContextParameter("breadcrumb");
```

**Related sections in this documentation**

- [Nuxeo - Special HTTP Headers](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_special-http-headers_index)
