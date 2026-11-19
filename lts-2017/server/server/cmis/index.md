---
"ft:title": "CMIS"
"ft:originId": "nuxeo_nxdoc_910_cmis_index"
---
<!-- source: nxdoc\910\cmis\index.html -->

[CMIS](https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=cmis) is the OASIS specification for content management interoperability. It allows client and servers to talk together in HTTP (REST with JSON, AtomPub or SOAP) using a unified domain model. The latest published version is [CMIS 1.1](http://docs.oasis-open.org/cmis/CMIS/v1.1/CMIS-v1.1.html).

Nuxeo supports CMIS through the following modules:

- The [Apache Chemistry OpenCMIS](http://chemistry.apache.org/java/opencmis.html) library (an Apache project to which Nuxeo is a contributor), which is a general-purpose Java library allowing developers to easily write CMIS
- Specific Nuxeo OpenCMIS connector bundles, allowing the Nuxeo Platform to be used as a CMIS server with the help of OpenCMIS. The CMIS connector is included in the Nuxeo Platform by default.

## Usage

The following documentation uses `http://localhost:8080/nuxeo` as the URL of the Nuxeo server but you can replace it with `http://NUXEO_SERVER/nuxeo` if you have another instance available.

You can access the different services from the following URLs:

- Browser Binding root URL: `http://localhost:8080/nuxeo/json/cmis`
- AtomPub service document: `http://localhost:8080/nuxeo/atom/cmis`
- SOAP WSDL for the repository service: `http://localhost:8080/nuxeo/webservices/cmis/RepositoryService?wsdl`

### JSON

!!! Tip
    The Browser Binding (JSON) endpoint is recommended, as it is faster and has more features than the other two endpoints.


You can use a CMIS 1.1 Browser Binding (JSON) client and point it at `http://localhost:8080/nuxeo/json/cmis`.

If you want to check the JSON returned using the command line, this can be done using `curl` or `wget`:

```
curl -u Administrator:Administrator http://localhost:8080/nuxeo/json/cmis | json_pp
```

This will give you the description of the default repository:

```
{
   "default" : {
      "cmisVersionSupported" : "1.1",
      "productName" : "Nuxeo OpenCMIS Connector",
      "productVersion" : "8.10",
      "vendorName" : "Nuxeo",
      "repositoryName" : "Nuxeo Repository default",
      "repositoryDescription" : "Nuxeo Repository default",
      "repositoryUrl" : "http://localhost:8080/nuxeo/json/cmis/default/",
      "thinClientURI" : "http://localhost:8080/nuxeo/",
      "repositoryId" : "default",
      "rootFolderId" : "fe7944e0-3d44-4abc-90d4-64e0e07c63c7",
      "rootFolderUrl" : "http://localhost:8080/nuxeo/json/cmis/default/root",
      "latestChangeLogToken" : "42",
      "capabilities" : {
         "capabilityChanges" : "objectidsonly",
         "capabilityVersionSpecificFiling" : false,
         "capabilityMultifiling" : false,
         "capabilityContentStreamUpdatability" : "pwconly",
         "capabilityQuery" : "bothcombined",
         "capabilityACL" : "manage",
         "capabilityRenditions" : "read",
         "capabilityPWCSearchable" : true,
         "capabilityOrderBy" : null,
         "capabilityPWCUpdatable" : true,
         "capabilityGetDescendants" : true,
         "capabilityUnfiling" : false,
         "capabilityAllVersionsSearchable" : true,
         "capabilityGetFolderTree" : true,
         "capabilityJoin" : "none"
         "capabilityNewTypeSettableAttributes" : { ... },
         "capabilityCreatablePropertyTypes" : {
            "canCreate" : []
         },
      },
      "aclCapabilities" : {
         "propagation" : "propagate",
         "supportedPermissions" : "repository",
         "permissionMapping" : [ ... ],
         "permissions" : [ ... ]
         ]
      },
      "changesIncomplete" : false,
      "changesOnType" : [
         "cmis:document",
         "cmis:folder"
      ],
      "principalIdAnyone" : "Everyone",
      "principalIdAnonymous" : "Guest",
      "extendedFeatures" : [
         {
            "description" : "Adds an additional DateTime format for the Browser Binding.",
            "commonName" : "Browser Binding DateTime Format",
            "versionLabel" : "1.0",
            "id" : "http://docs.oasis-open.org/ns/cmis/extension/datetimeformat",
            "url" : "https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=cmis"
         }
      ]
   }
}
```

To do a query you can do:

```
curl -u Administrator:Administrator "http://localhost:8080/nuxeo/json/cmis/default?cmisselector=query&succinct=true&q=SELECT+cmis:objectId,+dc:title+FROM+cmis:folder+WHERE+dc:title+=+'Workspaces'" | json_pp
```

Which returns:

```
{
   "numItems" : 1,
   "hasMoreItems" : false,
   "results" : [
      {
         "succinctProperties" : {
            "cmis:objectTypeId" : "WorkspaceRoot",
            "cmis:objectId" : "96e9e7b9-75be-4123-888d-ca89af7c8da3",
            "dc:title" : "Workspaces"
         }
      }
   ]
}
```

### AtomPub

You can use a CMIS 1.1 AtomPub client and point it at `http://localhost:8080/nuxeo/atom/cmis`.

(Since Nuxeo 7.10, a legacy CMIS 1.0 AtomPub endpoint is also available at `http://localhost:8080/nuxeo/atom/cmis10` . This is provided for old clients that cannot be upgraded.)

If you want to check the AtomPub XML returned using the command line, this can be done using `curl` or `wget`:

```
curl -u Administrator:Administrator http://localhost:8080/nuxeo/atom/cmis
```

To do a query you can do:

```
curl -u Administrator:Administrator "http://localhost:8080/nuxeo/atom/cmis/default/query?q=SELECT+cmis:objectId,+dc:title+FROM+cmis:folder+WHERE+dc:title+=+'Workspaces'&searchAllVersions=true"
```

You should probably pipe this through `tidy` if you want a readable output:

```
... | tidy -q -xml -indent -wrap 999
```

**Notes**

- The `searchAllVersions=true` part is mandatory if you want something equivalent to what you see in Nuxeo (which often contains mostly private working copies).
- In order to fetch custom metadata, you must restrict the selection to document types that contain the metadata. For example, if you have a metadata "custom" in a document type "mytype", then your query would be something like:

          curl -u Administrator:Administrator "http://localhost:8080/nuxeo/atom/cmis/default/query?q=SELECT+cmis:objectId,+mytype:custom+FROM+mytype&searchAllVersions=true"


### SOAP

The following SOAP endpoints are available:

- `http://localhost:8080/nuxeo/webservices/cmis/RepositoryService?wsdl`
- `http://localhost:8080/nuxeo/webservices/cmis/DiscoveryService?wsdl`
- `http://localhost:8080/nuxeo/webservices/cmis/ObjectService?wsdl`
- `http://localhost:8080/nuxeo/webservices/cmis/NavigationService?wsdl`
- `http://localhost:8080/nuxeo/webservices/cmis/VersioningService?wsdl`
- `http://localhost:8080/nuxeo/webservices/cmis/RelationshipService?wsdl`
- `http://localhost:8080/nuxeo/webservices/cmis/MultiFilingService?wsdl`
- `http://localhost:8080/nuxeo/webservices/cmis/ACLService?wsdl`
- `http://localhost:8080/nuxeo/webservices/cmis/PolicyService?wsdl`

Authentication is done using Web Services Security (WSS) UsernameToken.

Here is a working example of a SOAP message to the DiscoveryService:

```
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ns="http://docs.oasis-open.org/ns/cmis/messaging/200908/">
  <soapenv:Header>
    <Security xmlns="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd">
      <UsernameToken>
        <Username>Administrator</Username>
        <Password>Administrator</Password>
      </UsernameToken>
    </Security>
  </soapenv:Header>
  <soapenv:Body>
    <ns:query>
      <ns:repositoryId>default</ns:repositoryId>
      <ns:statement>SELECT cmis:objectid, dc:title FROM cmis:document WHERE dc:title = 'Workspaces'</ns:statement>
      <ns:maxItems>20</ns:maxItems>
      <ns:skipCount>0</ns:skipCount>
    </ns:query>
  </soapenv:Body>
</soapenv:Envelope>
```

### CMIS Clients

Several free clients for CMIS 1.1 are available. The most complete is the [CMIS Workbench](http://chemistry.apache.org/java/developing/tools/dev-tools-workbench.html), part of OpenCMIS.

Developers can use the [Chemistry libraries](http://chemistry.apache.org/) to produce their own client (Java, Python, PHP, .NET). Documentation and sample for using OpenCMIS libraries can be found on the [OpenCMIS developer wiki](http://chemistry.apache.org/java/developing/index.html) with also [example code](http://chemistry.apache.org/java/examples/index.html) and [how-to guides](http://chemistry.apache.org/java/how-to/index.html).

### From Java Code Within a Nuxeo Component

To create, delete or modify documents, folders and relations just use the regular `CoreSession` API of Nuxeo. To perform CMISQL queries (for instance to be able to perform `JOIN` that are not supported by the default `NXQL` query language) have a look at the page [Using CMISQL from Java](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_using-cmisql-from-java_index).

## Capabilities

The Nuxeo OpenCMIS connector implements the following capabilities from the specification:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th colspan="3"><strong>Navigation Capabilities</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td>Get descendants supported</td>
<td><em>Yes</em></td>
</tr>
<tr>
<td></td>
<td>Get folder tree supported</td>
<td><em>Yes</em></td>
</tr>
<tr>
<td></td>
<td>Order By supported</td>
<td><em>Custom</em></td>
</tr>
<tr>
<td colspan="3"><strong>Object Capabilities</strong></td>
</tr>
<tr>
<td></td>
<td>Content stream updates</td>
<td><em>PWC only</em></td>
</tr>
<tr>
<td></td>
<td>Changes</td>
<td><em>Object IDs only</em></td>
</tr>
<tr>
<td></td>
<td>Renditions</td>
<td><em>Read</em></td>
</tr>
<tr>
<td colspan="3"><strong>Filing Capabilities</strong></td>
</tr>
<tr>
<td></td>
<td>Multifiling supported</td>
<td>_No_</td>
</tr>
<tr>
<td></td>
<td>Unfiling supported</td>
<td>_No_</td>
</tr>
<tr>
<td></td>
<td>Version-specific filing supported</td>
<td>_No_</td>
</tr>
<tr>
<td colspan="3"><strong>Versioning Capabilities</strong></td>
</tr>
<tr>
<td></td>
<td>PWC updatable</td>
<td><em>Yes</em></td>
</tr>
<tr>
<td></td>
<td>PWC searchable</td>
<td><em>Yes</em></td>
</tr>
<tr>
<td></td>
<td>All versions searchable</td>
<td><em>Yes</em></td>
</tr>
<tr>
<td colspan="3"><strong>Query Capabilities</strong></td>
</tr>
<tr>
<td></td>
<td>Query</td>
<td><em>Both combined</em></td>
</tr>
<tr>
<td></td>
<td>Joins</td>
<td><em>None</em><br>(<em>Inner and outer</em> if <code>org.nuxeo.cmis.joins=true</code>)</td>
</tr>
<tr>
<td colspan="3"><strong>Type Capabilities</strong></td>
</tr>
<tr>
<td></td>
<td>Create property types</td>
<td>_No_</td>
</tr>
<tr>
<td></td>
<td>New type settable attributes</td>
<td><em>None</em></td>
</tr>
<tr>
<td colspan="3"><strong>ACL Capabilities</strong></td>
</tr>
<tr>
<td></td>
<td>ACLs</td>
<td><em>Manage</em></td>
</tr>
<tr>
<td></td>
<td>ACLs propagation</td>
<td><em>Propagate</em></td>
</tr>
<tr>
<td></td>
<td>Supported permissions</td>
<td><em>Repository</em></td>
</tr>
</tbody>
</table>

## Model Mapping

The following describes how Nuxeo documents are mapped to CMIS objects and vice versa.

- Only Nuxeo documents including the "dublincore" schema are visible in CMIS.
- Complex properties are not visible in CMIS by default, as this notion does not exist in CMIS. However, if the server is configured to do so, they can be exposed as JSON-encoded strings (since Nuxeo 7.1, see [NXP-14474](https://jira.nuxeo.com/browse/NXP-14474)).
- Dynamic facets are visible as CMIS 1.1 secondary types (since Nuxeo 7.1, see [NXP-15070](https://jira.nuxeo.com/browse/NXP-15070)).
- Proxy documents are visible in CMIS if the system property `org.nuxeo.cmis.proxies=true` (since Nuxeo 8.3 / Nuxeo 7.10-HF08 (default `true` since Nuxeo 9.1, `false` in previous versions), see [NXP-17313](https://jira.nuxeo.com/browse/NXP-17313) and [NXP-21828](https://jira.nuxeo.com/browse/NXP-21828)).
- Secondary content streams are not visible as renditions. Only the Nuxeo thumbnail and renditions explicitly made available through the Nuxeo RenditionService are visible.
- Documents in the Nuxeo trash (those whose `nuxeo:lifecycleState` is `deleted`) are not visible in CMIS, unless an explicit query using the `nuxeo:lifecycleState` property is done.

This mapping may change to be more comprehensive in future Nuxeo Platform versions.

## Nuxeo-Specific System Properties

In addition to the system properties defined in the CMIS specification under the `cmis:` prefix, the Nuxeo Platform adds some additional properties under the `nuxeo:` prefix:

- `nuxeo:isVersion`: To distinguish between archived (read-only revision) and live documents (that can be edited).
- `nuxeo:lifecycleState`: To access the lifecycle state of a document. By default only document in non `deleted` state will be returned in CMISQL queries unless and explicit `nuxeo:lifecycleState` predicate is specified in the `WHERE` clause of the query.
- `nuxeo:secondaryObjectTypeIds`: Makes it possible to access the facets of a document. Those facets can be static (as defined in the type definitions) or dynamic (each document instance can have declared facets).
- `nuxeo:contentStreamDigest`: The low level, MD5 or SHA1 digest of blobs stored in the repository. The algorithm used to compute the digest is dependent on the configuration of the `BinaryManager` component of the Nuxeo repository.
- `nuxeo:isCheckedIn`: For live documents, distinguishes between the checked-in and checked-out state.
- `nuxeo:parentId`: Like `cmis:parentId` but also available on Document objects (which is possible because the Nuxeo Platform does not have direct multi-filing).
- `nuxeo:pathSegment`: The last path segment of the document (`ecm:name` in NXQL).
- `nuxeo:pos`: The position of an object in its containing folder, if that folder is ordered, or `null` otherwise.

All these properties can be used as regular CMIS properties and in a CMISQL query (in a `SELECT`, `WHERE` or `ORDER BY` clause where relevant), except for `nuxeo:contentStreamDigest` which can only be read in query results or by introspecting the properties of the `ObjectData` representation of a document.

## Use Cases

### Document Capture Integration with Ephesoft

Ephesoft is an advanced document capture and data extraction solution to help businesses run more efficiently. It automatically classifies and extracts data from any type of document. Ephesoft has a CMIS interface, which ease the integration with Nuxeo.

Ephesoft has a CMIS import plugin and a CMIS export plugin so that it can ingest documents stored in Nuxeo to extract information and send back the extraction results to Nuxeo.

#### CMIS Import

Ephesoft monitors a specified folder for a new file (as a hot folder) using a cron job, and process any new document in an Ephesoft batch. Ephesoft uses a "technical" Nuxeo property to tag the document as processed, in order to not process twice the same document (for example, a custom property called `invoice:status` passes from `To process` to `Processed`).

<img src="../images/ephesoft_cmis_import.png" alt="image" width="600">

In the picture above:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Parameter</th>
<th>Value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Server URL</td>
<td><code>http://localhost:8080/nuxeo/atom/cmis</code></td>
<td>Nuxeo CMIS URL</td>
</tr>
<tr>
<td>Username</td>
<td><code>ephesoft</code></td>
<td>Username of the technical account to create a connexion between Nuxeo and Ephesoft. This user needs <strong>WRITE</strong> permission on the documents</td>
</tr>
<tr>
<td>Password</td>
<td><code>mySecretPassword</code></td>
<td>Password of the technical account</td>
</tr>
<tr>
<td>Repository Id</td>
<td><code>default</code></td>
<td>Generally <code>default</code>. You can read it from the downloaded file when you enter in a web browser the CMIS Server URL</td>
</tr>
<tr>
<td>File Extension</td>
<td><code>pdf;tif</code></td>
<td>Cannot be changed</td>
</tr>
<tr>
<td>Folder</td>
<td><code>default/domain/workspaces/folder1</code></td>
<td>Folder path of the hot folder. The initial <code>/</code> <strong>should not</strong> be written</td>
</tr>
<tr>
<td>Property</td>
<td><code>invoice:status</code></td>
<td>Property used by Ephesoft to check which document has been processed</td>
</tr>
<tr>
<td>Value</td>
<td><code>To process</code></td>
<td>Each document with <code>invoice:status=To Process</code> will be sent to Ephesoft</td>
</tr>
<tr>
<td>New Value</td>
<td><code>Processed</code></td>
<td>When Ephesoft processes a document, Ephesoft will update the <code>invoice:status</code> to <code>Processed</code></td>
</tr>
<tr>
<td>CMIS Version</td>
<td><code>1.1</code></td>
<td>Value of the CMIS implementation</td>
</tr>
<tr>
<td>Enabled</td>
<td><code>true</code></td>
<td>To activate the CMIS Import</td>
</tr>
</tbody>
</table>

!!! Tip
    Don't forget to activate the CMIS import by uncommenting the `<import resource="classpath:/META-INF/applicationContext-dcma-mail-import.xml" />` line of the `applicationContext.xml` file as the CMIS import is disabled by default.


!!! Caution
    With the standard CMIS import addon, you can't keep the original Nuxeo property values from the input to the output. One possible workaround is to check if the binary you're processing has any file property (contained for example in the EXIF or IPTC format) that you can use to perform a synchronization process. The best practice is to use the CMIS REST API instead of the CMIS Import addon to get more flexibility.


#### CMIS Export

When a document is processed in Ephesoft, it means the platform has classified and extracted the information from the document. Instead of exporting the binary files in a filesystem folder, along with its XML document (corresponding to the field properties), you can export them into Nuxeo with the CMIS export addon. The configuration is quite easy:

1. Activate the CMIS Export in your Ephesoft batch class modules
2. Map the Ephesoft property fields with the Nuxeo property fields in the `DLF-attributes-mapping.properties`

        invoice=Invoice
        invoice.number=invoice:number
        invoice.details=dc:description
        ...

3. Configure the CMIS export properties:

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/910/cmis/ephesoft_cmis_export.png" alt="image" width="600"> -->

Here is the list of the most important properties:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Parameter</th>
<th>Value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Cmis Root Folder Name</td>
<td><code>default-domain/workspaces/invoices_processed</code></td>
<td>Nuxeo Folder where Ephesoft exports the documents and its properties. The initial <code>/</code> <strong>should not</strong> be written</td>
</tr>
<tr>
<td>Cmis Upload File Extension</td>
<td><code>tif</code></td>
<td>It can be either <code>tif</code> or <code>pdf</code></td>
</tr>
<tr>
<td>Cmis Server URL</td>
<td><code>http://localhost:8080/nuxeo/atom/cmis</code></td>
<td>Nuxeo CMIS URL</td>
</tr>
<tr>
<td>Cmis Server User Name</td>
<td><code>ephesoft</code></td>
<td>Username of the technical account to create a connexion between Nuxeo and Ephesoft. This user needs <strong>WRITE</strong> permission on the <code>Cmis Root Folder Name</code> to upload documents</td>
</tr>
<tr>
<td>Cmis Server Switch ON/OFF</td>
<td><code>ON</code></td>
<td>If set to OFF, the CMIS export is disabled</td>
</tr>
<tr>
<td>CMIS Export File Name</td>
<td><code>$BATCH_IDENTIFIER &amp; _ &amp; $DOCUMENT_ID</code></td>
<td><code>dc:title</code> value of the exported document. Any extracted information from the document can be reused with the <code>$</code> character</td>
</tr>
</tbody>
</table>

### Custom CMIS Integration

[Watch this 15 min video](https://nuxeo.wistia.com/medias/rzvybdq540) presenting a custom case-processing application started from scratch, leveraging CMIS.

## Resources

### Source Code

- The Nuxeo OpenCMIS connector source code on GitHub: [https://github.com/nuxeo/nuxeo-chemistry](https://github.com/nuxeo/nuxeo-chemistry).
- The Apache Chemistry OpenCMIS source code on Apache's Subversion server: [https://svn.apache.org/repos/asf/chemistry/opencmis/trunk](https://svn.apache.org/repos/asf/chemistry/opencmis/trunk).

### Documentation

- [CMIS 1.1 (HTML)](http://docs.oasis-open.org/cmis/CMIS/v1.1/CMIS-v1.1.html),
- [CMIS 1.1 (PDF)](http://docs.oasis-open.org/cmis/CMIS/v1.1/CMIS-v1.1.pdf) (1.3 MB).

### Slide Decks

- [CMIS and Apache Chemistry](http://www.slideshare.net/efge/cmis-and-apache-chemistry-apachecon-2010), ApacheCon 2010 presentation on SlideShare

### Blog Posts

- [CMIS: A Tale of Versioning](http://www.nuxeo.com/blog/cmis-tale-versioning/)
- [Direct Document Capture in Nuxeo Using Ephesoft and CMIS](http://www.nuxeo.com/blog/direct-document-capture-nuxeo-using-ephesoft-cmis/)
- [Complex Types, Multiple Streams and Renditions in CMIS!](http://www.nuxeo.com/blog/complex-types-multiple-streams-renditions-cmis/)
