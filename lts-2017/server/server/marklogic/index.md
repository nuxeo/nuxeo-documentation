---
"ft:title": "MarkLogic"
"ft:originId": "nuxeo_nxdoc_910_marklogic_index"
---
<!-- source: nxdoc\910\marklogic\index.html -->

*Document-Based Storage* is an architectural abstraction in the Nuxeo Platform that allows the storage of documents in a document-oriented store, for instance NoSQL databases.

The Nuxeo Platform supports the following MarkLogic version:

MarkLogic 8.0

## Installation

### Nuxeo Package Installation

This addon requires no specific installation steps. It can be installed like any other package with [nuxeoctl command line](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_installing-a-new-package-on-your-instance_index) or [from the Update Center](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_installing-a-new-package-on-your-instance_index).

### Databases

In order to run Nuxeo on MarkLogic, you need to have two databases. One for documents and another one for modules. You can achieve that with MarkLogic administration GUI under `Databases`.

By default Nuxeo stores its information in the database `nuxeo`. By convention we use `nuxeo-modules` as modules database.

### XDBC Server Installation

You need to create a new XDBC App Server linked to the `nuxeo` database and `nuxeo-modules` modules, as described [in the MarkLogic documentation](https://docs.marklogic.com/guide/admin/http). Main installation information is:

- Set `/` value in root input.
- Choose a server name and a port (for example 8010).
- Select the `nuxeo` database in the database input.
- Select the `nuxeo-modules` database in the modules input.

### User permissions

#### Roles

In order to secure your database access, you can create new roles to protect it. Under Security/Roles, create:

A new role named `nuxeo-reader`, with:

- Roles: rest-reader
- Execute Privileges: xdbc:eval, xdbc:eval-in, xdbc:invoke, xdbc:invoke-in, xdbc:spawn, xdbc:spawn-in, xdmp:value, xdmp:with-namespaces

A new role named `nuxeo-writer`, with:

- Roles: rest-writer, nuxeo-reader
- Execute Privileges: any-collection, any-uri, xdbc:insert, xdbc:insert-in
- Default permissions: add nuxeo-reader with read capability, nuxeo-writer with update capability and nuxeo-writer with insert capability

#### Users

Under Security/Users, create a new user to use in MarkLogic connector to access to your database through XDBC app server. Choose a username and password, and add `nuxeo-reader` and `nuxeo-writer` in Roles section.

### Modules

The MarkLogic connector needs some modules in order to properly work. These modules are used to update documents, lock/unlock them or search them (NXQL search).

A module is basically a regular document stored in the module database, here `nuxeo-modules`.

You can use the qconsole to insert properly modules in the modules database, you can access it here: `http://[IP]:8000/qconsole/`

Below the steps to insert modules:

- Create a new Query in qconsole
- Declare a variable containing the content of `xqy` file, like: `let $module := '...'`.
- Declare a variable containing right permissions to execute module, like: `let $permissions := ( xdmp:permission("[PERMISSION]", "execute") )`.
- Finally, insert the module in database, like: `return xdmp:document-insert("[PATH]", text { $module }, $permissions)`.

You should have for each modules something like this:

```
let $module :=
'
[MODULE_CONTENT]
'
let $permissions := (
  xdmp:permission("[PERMISSION]", "execute")
)

return xdmp:document-insert("[PATH]", text { $module }, $permissions)
```

See the matrix above for variables:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Module</th>
<th>Content</th>
<th>Permission</th>
<th>Path</th>
</tr>
</thead>
<tbody>
<tr>
<td>patch.xqy</td>
<td><a href="https://github.com/nuxeo/nuxeo-core-storage-marklogic/blob/master/src/main/resources/patch.xqy">Here</a></td>
<td><code>nuxeo-writer</code></td>
<td>/ext/nuxeo/patch.xqy</td>
</tr>
<tr>
<td>set-lock.xqy</td>
<td><a href="https://github.com/nuxeo/nuxeo-core-storage-marklogic/blob/master/src/main/resources/set-lock.xqy">Here</a></td>
<td><code>nuxeo-writer</code></td>
<td>/ext/nuxeo/set-lock.xqy</td>
</tr>
<tr>
<td>remove-lock.xqy</td>
<td><a href="https://github.com/nuxeo/nuxeo-core-storage-marklogic/blob/master/src/main/resources/remove-lock.xqy">Here</a></td>
<td><code>nuxeo-writer</code></td>
<td>/ext/nuxeo/remove-lock.xqy</td>
</tr>
<tr>
<td>extract.xqy</td>
<td><a href="https://github.com/nuxeo/nuxeo-core-storage-marklogic/blob/master/src/main/resources/extract.xqy">Here</a></td>
<td><code>nuxeo-reader</code></td>
<td>/ext/nuxeo/extract.xqy</td>
</tr>
</tbody>
</table>

## Configuration

Once you installed the Nuxeo MarkLogic addon, set up the access to the MarkLogic server in [`nuxeo.conf`](https://doc.nuxeo.com/nxdoc/910/configuration-parameters-index-nuxeoconf/). The following properties are available:

- `nuxeo.marklogic.host`: The MarkLogic server, defaults to `localhost`
- `nuxeo.marklogic.port`: The MarkLogic XDBC App Server port, defaults to `8010`
- `nuxeo.marklogic.user`: The MarkLogic user to login to App Server, defaults to `nuxeo`
- `nuxeo.marklogic.password`: The user password, defaults to `password`
- `nuxeo.marklogic.ssl`: The SSL switcher, defaults to false, set it to true to enable ssl encryption to your MarkLogic server

!!! Note
    **SSL tunnel:** The SSL mechanism relies on the JVM truststore. Your MarkLogic server certificate must be valid or you need to import your certificate into the [JVM truststore](https://docs.oracle.com/cd/E19830-01/819-4712/ablqw/index.html).


The package installation added the `marklogic` template to your existing list of templates (`nuxeo.templates`) in `nuxeo.conf`.

You **must keep** the template corresponding to your SQL database in `nuxeo.templates`, because the SQL database may still be used for other things (directories, audit, etc.). For instance you could have:

```
nuxeo.templates=postgresql,marklogic
```

or

```
nuxeo.templates=default,marklogic
```

### Range Index Configuration

In order to properly work, MarkLogic needs a range element index for each elements you want to compare using `<`, `<=`, `>=` or `>` in a NXQL query.

We also use range index in order to query some elements. To leverage on range indexes, we need to use a different kind of MarkLogic function during NXQL -> MarkLogic query conversion. In order to enable this behavior, you need to add the Nuxeo element in repository configuration. You need to use `range-element-index` to declare a Nuxeo element to be queried with the range index behavior. The element name in repository configuration are the Nuxeo ones, for example we declare `ecm:parentId` in the repository configuration and we create `ecm__parentId` in MarkLogic. Below the default configuration of repository:

```
<extension target="org.nuxeo.ecm.core.storage.marklogic.MarkLogicRepositoryService" point="repository">
  <repository name="test" label="MarkLogic Repository">
    ...
    <range-element-indexes>
      <range-element-index type="string">ecm:id</range-element-index>
      <range-element-index type="string">ecm:parentId</range-element-index>
      <range-element-index type="string">ecm:ancestorIds</range-element-index>
      <range-element-index type="string">ecm:versionSeriesId</range-element-index>
      <range-element-index type="string">ecm:proxyTargetId</range-element-index>
      <range-element-index type="string">ecm:proxySeriesId</range-element-index>
      <range-element-index type="string">ecm:racl</range-element-index> <!-- Technical element -->
      <range-element-index type="string">ecm:name</range-element-index>
      <range-element-index type="string">ecm:primaryType</range-element-index>
      <range-element-index type="string">ecm:lifeCycleState</range-element-index>
      <range-element-index type="string">dc:title</range-element-index>
      <range-element-index type="dateTime">dc:created</range-element-index>
      <range-element-index type="dateTime">dc:modified</range-element-index>
      <range-element-index type="string">rend:renditionName</range-element-index>
      <range-element-index type="dateTime">rend:modificationDate</range-element-index>
      <range-element-index type="dateTime">rend:sourceModificationDate</range-element-index>
      <range-element-index type="string">collectionMember:collectionIds</range-element-index>
      <range-element-index type="dateTime">nt:dueDate</range-element-index>
      <range-element-index type="dateTime">dc:issued</range-element-index>
      <range-element-index type="string">webc:name</range-element-index>
    </range-element-indexes>
    ...
  </repository>
</extension>
```

Here's a list of basic Nuxeo elements needing a range element index:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Nuxeo Element (NXQL name)</th>
<th>MarkLogic Element</th>
<th>Scalar Type</th>
</tr>
</thead>
<tbody>
<tr>
<td>ecm:id (ecm:uuid)</td>
<td>ecm__id</td>
<td>string</td>
</tr>
<tr>
<td>ecm:parentId</td>
<td>ecm__parentId</td>
<td>string</td>
</tr>
<tr>
<td>ecm:ancestorId</td>
<td>ecm__ancestorIds__item</td>
<td>string</td>
</tr>
<tr>
<td>ecm:versionSeriesId (ecm:versionVersionableId)</td>
<td>ecm__versionSeriesId</td>
<td>string</td>
</tr>
<tr>
<td>ecm:proxyTargetId</td>
<td>ecm__proxyTargetId</td>
<td>string</td>
</tr>
<tr>
<td>ecm:proxyVersionableId</td>
<td>ecm__proxyVersionSeriesId</td>
<td>string</td>
</tr>
<tr>
<td>ecm:__read_acl</td>
<td>ecm__racl</td>
<td>string</td>
</tr>
<tr>
<td>ecm:name</td>
<td>ecm__name</td>
<td>string</td>
</tr>
<tr>
<td>ecm:primaryType</td>
<td>ecm__primaryType</td>
<td>string</td>
</tr>
<tr>
<td>ecm:currentLifeCycleState</td>
<td>ecm__lifeCycleState</td>
<td>string</td>
</tr>
<tr>
<td>dc:title</td>
<td>dc__title</td>
<td>string</td>
</tr>
<tr>
<td>dc:created</td>
<td>dc__created</td>
<td>dateTime</td>
</tr>
<tr>
<td>dc:modified</td>
<td>dc__modified</td>
<td>dateTime</td>
</tr>
<tr>
<td>rend:renditionName</td>
<td>rend__renditionName</td>
<td>string</td>
</tr>
<tr>
<td>rend:modificationDate</td>
<td>rend__modificationDate</td>
<td>dateTime</td>
</tr>
<tr>
<td>rend:sourceModificationDate</td>
<td>rend__sourceModificationDate</td>
<td>dateTime</td>
</tr>
<tr>
<td>collectionMember:collectionIds</td>
<td>collectionMember__collectionIds__item</td>
<td>string</td>
</tr>
<tr>
<td>nt:dueDate</td>
<td>nt__dueDate</td>
<td>dateTime</td>
</tr>
<tr>
<td>dc:issued</td>
<td>dc__issued</td>
<td>dateTime</td>
</tr>
<tr>
<td>webc:name</td>
<td>webc__name</td>
<td>string</td>
</tr>
<tr>
<td>created</td>
<td>created</td>
<td>dateTime</td>
</tr>
<tr>
<td>replaced</td>
<td>replaced</td>
<td>dateTime</td>
</tr>
<tr>
<td>version-id</td>
<td>version-id</td>
<td>long</td>
</tr>
<tr>
<td>begin</td>
<td>begin</td>
<td>dateTime</td>
</tr>
<tr>
<td>end</td>
<td>end</td>
<td>dateTime</td>
</tr>
<tr>
<td>length</td>
<td>length</td>
<td>long</td>
</tr>
</tbody>
</table>

In order to create these indexes, go to your MarkLogic server configuration, under your database you'll find `Element Range Indexes`. In this section you can create a range element index for each elements with the correct scalar type. Leave `namespace uri` empty, set `range value positions` to false, and `invalid values` to ignore.

## Storage Restrictions

Due to the nature of DBS, we use a transaction model equivalent to READ UNCOMMITTED, which means that a transaction may read data written but not yet committed by another transaction.

Full-text configuration is disabled, you should use Elasticsearch with a suitable full-text configuration.

### Not Yet Implemented

The following features are planned for a later Nuxeo version but are not implemented currently:

- tags aren't supported ([NXP-17670](https://jira.nuxeo.com/browse/NXP-17670))
- querying n-th element of a list is not supported ([NXP-21187](https://jira.nuxeo.com/browse/NXP-21187))
- NOT NXQL constraints such as `item/*` can return false positive ([NXP-21184](https://jira.nuxeo.com/browse/NXP-21184))
- Range index querying is not supported on a date element

**Related pages in current documentation**

- [DBS](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_dbs_index)
