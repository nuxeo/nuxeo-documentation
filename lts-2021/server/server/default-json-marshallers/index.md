---
"ft:title": "Default JSON Marshallers"
"ft:originId": "nuxeo_nxdoc_2021_default-json-marshallers_index"
---
<!-- source: nxdoc\2021\default-json-marshallers\index.html -->

Each existing marshaller class has a detailed Javadoc. Please read the corresponding Javadoc to fully understand the generated JSON format and available parameters.

## Java-to-JSON Marshallers

### DocumentModel

`DocumentModel`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/document/DocumentModelJsonWriter.html">DocumentModelJsonWriter</a></td>
<td>Writes a document as JSON. It is enrichable and extendable.<br> <code>properties=*</code><br> Loads all document&#x27;s properties<br> <code>properties=dublincore,file</code><br> Loads only <code>dublincore</code> and <code>file</code> schemas<br> <code>fetch.document=properties</code><br> Loads every properties associated with a resolver<br> <code>fetch.document=versionLabel</code><br> Loads the versioning information<br> <code>fetch.document=lock</code><br> Loads the lock owner and the lock date<br></td>
</tr>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/permissions/ACLJsonEnricher.html">ACLJsonEnricher</a></td>
<td>Enriches a document, adding document ACLs. Activated with <code>enrichers.document=acls</code>.</td>
</tr>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/enrichers/BasePermissionsJsonEnricher.html">BasePermissionsJsonEnricher</a></td>
<td>Enriches a document, adding user&#x27;s permissions to the document. Activated with <code>enrichers.document=permissions</code>.</td>
</tr>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/enrichers/BreadcrumbJsonEnricher.html">BreadcrumbJsonEnricher</a></td>
<td>Enriches a document, adding the parent&#x27;s documents. Activated with <code>enrichers.document=breadcrumb</code>.</td>
</tr>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/enrichers/ChildrenJsonEnricher.html">ChildrenJsonEnricher</a></td>
<td>Enriches a document, adding the children documents. Activated with <code>enrichers.document=children</code>.</td>
</tr>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/enrichers/ContextualParametersJsonEnricher.html">ContextualParametersJsonEnricher</a></td>
<td>Enriches a document with free key/value pair. Only from the server side.<br> <code>String name = &quot;contextualParameters&quot;;</code><br> <code>Map&lt;String, String&gt; keyValues = ...;</code><br> <code>ctx.enrich(name).param(name, keyValues).get();</code></td>
</tr>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/preview/io/PreviewJsonEnricher.html">PreviewJsonEnricher</a></td>
<td>Enriches a document, adding the URL of its preview. Activated with <code>enrichers.document=preview</code>.</td>
</tr>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/thumbnail/io/ThumbnailJsonEnricher.html">ThumbnailJsonEnricher</a></td>
<td>Enriches a document, adding the URL of its thumbnail. Activated with <code>enrichers.document=thumbnail</code>.</td>
</tr>
</tbody>
</table>

`List<DocumentModel>`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/document/DocumentModelListJsonWriter.html">DocumentModelListJsonWriter</a></td>
<td>Writes a list of documents as JSON. Supports paginated lists and provides pagination information. Delegates the document&#x27;s writing to the Nuxeo Platform.</td>
</tr>
</tbody>
</table>

### ACP

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/document/ACPJsonWriter.html">ACPJsonWriter</a></td>
<td>Writes a set of access rights as JSON. Enrichable and extendable.</td>
</tr>
</tbody>
</table>

### DocumentType

`DocumentType`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/types/DocumentTypeJsonWriter.html">DocumentTypeJsonWriter</a></td>
<td>Writes a document&#x27;s type as JSON. Enrichable and extendable. Delegates the writing of the type&#x27;s schemas to the Nuxeo Platform.</td>
</tr>
</tbody>
</table>

`List<DocumentType>`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/types/DocumentTypeListJsonWriter.html">DocumentTypeListJsonWriter</a></td>
<td>Writes a list of document types as JSON. Supports paginated lists and provides pagination information. Delegates the type&#x27;s writing to the Nuxeo Platform.</td>
</tr>
</tbody>
</table>

### CompositeType

`CompositeType`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/types/FacetJsonWriter.html">FacetJsonWriter</a></td>
<td>Writes a document&#x27;s facet as JSON. Enrichable and extendable. Delegates the writing of the facet&#x27;s schemas to the Nuxeo Platform.</td>
</tr>
</tbody>
</table>

`List<CompositeType>`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/types/FacetListJsonWriter.html">FacetListJsonWriter</a></td>
<td>Writes a list of facets as JSON. Supports paginated lists and provides pagination information. Delegates the facet&#x27;s writing to the Nuxeo Platform.</td>
</tr>
</tbody>
</table>

### Schema

`Schema`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/types/SchemaJsonWriter.html">SchemaJsonWriter</a></td>
<td>Writes a schema as JSON. It is enrichable and extendable.</td>
</tr>
</tbody>
</table>

`List<Schema>`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/types/SchemaListJsonWriter.html">SchemaListJsonWriter</a></td>
<td>Writes a list of schemas as JSON. Supports paginated lists and provides pagination information. Delegates the schema&#x27;s writing to the Nuxeo Platform.</td>
</tr>
</tbody>
</table>

### Constraint

`Constraint`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/validation/ConstraintJsonWriter.html">ConstraintJsonWriter</a></td>
<td>Writes a validation constraint as JSON. Enrichable and extendable.</td>
</tr>
</tbody>
</table>

`List<Constraint>`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/validation/ConstraintListJsonWriter.html">ConstraintListJsonWriter</a></td>
<td>Writes a list of constraints as JSON. Supports paginated lists and provides pagination information. Delegates the constraint&#x27;s writing to the Nuxeo Platform.</td>
</tr>
</tbody>
</table>

### DocumentValidationReport

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/validation/DocumentValidationReportJsonWriter.html">DocumentValidationReportJsonWriter</a></td>
<td>Writes a validation report as JSON. Enrichable and extendable. Delegates the constraint&#x27;s writing to the Nuxeo Platform.</td>
</tr>
</tbody>
</table>

### NuxeoPrincipal

`NuxeoPrincipal`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/usermanager/io/NuxeoPrincipalJsonWriter.html">NuxeoPrincipalJsonWriter</a></td>
<td>Writes a user as JSON. Enrichable and extendable.</td>
</tr>
</tbody>
</table>

`List<NuxeoPrincipal>`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/usermanager/io/NuxeoPrincipalListJsonWriter.html">NuxeoPrincipalListJsonWriter</a></td>
<td>Writes a list of users as JSON. Supports paginated lists and provides pagination information. Delegates the user&#x27;s writing to the Nuxeo Platform.</td>
</tr>
</tbody>
</table>

### NuxeoGroup

`NuxeoGroup`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/usermanager/io/NuxeoGroupJsonWriter.html">NuxeoGroupJsonWriter</a></td>
<td>Writes a group as JSON. It is enrichable and extendable.</td>
</tr>
</tbody>
</table>

`List<NuxeoGroup>`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/usermanager/io/NuxeoGroupListJsonWriter.html">NuxeoGroupListJsonWriter</a></td>
<td>Writes a list of groups as JSON. Supports paginated lists and provides pagination information. Delegates the group&#x27;s writing to the Nuxeo Platform.</td>
</tr>
</tbody>
</table>

### DirectoryEntry

`DirectoryEntry`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/directory/io/DirectoryEntryJsonWriter.html">DirectoryEntryJsonWriter</a></td>
<td>Writes a directory entry as JSON. Enrichable and extendable.<br> <code>fetch.directoryEntry=parent</code><br> Loads the entry&#x27;s <code>parent</code> field as the corresponding entry in the same directory. Useful for <code>dc:subjects</code> or <code>dc:coverage</code> values.<br> <code>translate.directoryEntry=label</code><br> Translates the label if it matches an existing <code>l10n</code> key. Useful for <code>dc:nature</code> values.</td>
</tr>
</tbody>
</table>

`List<DirectoryEntry>`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/directory/io/DirectoryEntryListJsonWriter.html">DirectoryEntryListJsonWriter</a></td>
<td>Writes a list of directory entries as JSON. Supports paginated lists and provides pagination information. Delegates the directory entries writing to the Nuxeo Platform.</td>
</tr>
</tbody>
</table>

### LogEntry

`LogEntry`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/audit/io/LogEntryJsonWriter.html">LogEntryJsonWriter</a></td>
<td>Writes an audit entry to JSON. Enrichable and extendable.</td>
</tr>
</tbody>
</table>

`List<LogEntry>`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/audit/io/LogEntryListJsonWriter.html">LogEntryListJsonWriter</a></td>
<td>Writes a list of audit entries to JSON. Enrichable and extendable. Delegates the entries writing to the Nuxeo Platform.</td>
</tr>
</tbody>
</table>

### DocumentRoute

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/8.3/javadoc/org/nuxeo/ecm/platform/routing/core/io/DocumentRouteWriter.html">DocumentRouteWriter</a></td>
<td>Writes a workflow instance (DocumentRoute) as JSON. Enrichable and extendable.<br> <code>fetch.workflow=initiator</code><br> Resolves the initiator<br> <code>fetch.workflow=attachedDocumentIds</code><br> Resolves the attached document IDs</td>
</tr>
</tbody>
</table>

### Task

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/8.3/javadoc/org/nuxeo/ecm/platform/routing/core/io/TaskWriter.html">TaskWriter</a></td>
<td>Writes a task as JSON. Enrichable and extendable.<br> <code>fetch.task=actors</code><br> Resolves the actors.<br> <code>fetch.task=targetDocumentIds</code><br> Resolves the target document Ids</td>
</tr>
</tbody>
</table>

## JSON-to-Java Marshallers

### DocumentModel

`DocumentModel`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/document/DocumentModelJsonReader.html">DocumentModelJsonReader</a></td>
<td>Reads a document from JSON. Supports either reference or JSON object for extended fields value.<br> If an uid is specified, it will update the existing document with the given properties. The result is a <code>DocumentModelImpl</code> ready to save. Otherwise, you have to specify the name and the type of the document and the result is a <code>SimpleDocumentModel</code>.</td>
</tr>
</tbody>
</table>

`List<DocumentModel>`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/io/marshallers/json/document/DocumentModelListJsonReader.html">DocumentModelListJsonReader</a></td>
<td>Reads a list of document from JSON. Delegates the document&#x27;s reading to the Nuxeo Platform.</td>
</tr>
</tbody>
</table>

### NuxeoPrincipal

`NuxeoPrincipal`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/usermanager/io/NuxeoPrincipalJsonReader.html">NuxeoPrincipalJsonReader</a></td>
<td>Reads a user from JSON.</td>
</tr>
</tbody>
</table>

`List<NuxeoPrincipal>`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/usermanager/io/NuxeoPrincipalListJsonReader.html">NuxeoPrincipalListJsonReader</a></td>
<td>Reads a list of users from JSON. Delegates the user&#x27;s reading to the Nuxeo Platform.</td>
</tr>
</tbody>
</table>

### NuxeoGroup

`NuxeoGroup`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/usermanager/io/NuxeoGroupJsonReader.html">NuxeoGroupJsonReader</a></td>
<td>Reads a group from JSON.</td>
</tr>
</tbody>
</table>

`List<NuxeoGroup>`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/usermanager/io/NuxeoGroupListJsonReader.html">NuxeoGroupListJsonReader</a></td>
<td>Reads a list of groups from JSON. Delegates the group&#x27;s reading to the Nuxeo Platform.</td>
</tr>
</tbody>
</table>

### DirectoryEntry

`DirectoryEntry`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/directory/io/DirectoryEntryJsonReader.html">DirectoryEntryJsonReader</a></td>
<td>Reads a directory entry from JSON.</td>
</tr>
</tbody>
</table>

`List<DirectoryEntry>`

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Java Class</th>
<th>Behavior</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/directory/io/DirectoryEntryListJsonReader.html">DirectoryEntryListJsonReader</a></td>
<td>Reads a list of directory entries from JSON. Delegates the directory entries reading to the Nuxeo Platform.</td>
</tr>
</tbody>
</table>
