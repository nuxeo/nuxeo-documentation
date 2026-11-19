---
"ft:title": "Call Nuxeo From an External Application"
"ft:originId": "nuxeo_nxdoc_1010_call-nuxeo-from-external-app_index"
---
<!-- source: nxdoc\1010\call-nuxeo-from-external-app\index.html -->

## Goal

Accelerate the implementation of Nuxeo Platform features surfacing into an external application by providing clear guidelines on which API to use and what to pay attention to.

Here are some examples:

- Nuxeo Salesforce Connector
- Nuxeo Outlook Connector

## General Recommendations

- Use the default **Nuxeo automation operations**. You can get the list of all default operation in [Nuxeo Explorer](https://explorer.nuxeo.com/nuxeo/site/distribution/Nuxeo%20Platform%20LTS%202019-10.10/listOperations). Indeed, the external application should make as few as possible assumptions about the Nuxeo side. Using automation operations is a good way to do that. On the other hand, the logic that has nothing to do with Nuxeo should be in the external app.
- Use **REST API operation**. The REST API documentation is versioned and available in the [Nuxeo Documentation](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_index) website.
- Use the **supported Nuxeo clients**: Java, Javascript, Python, .NET and PHP. More information on the [Client SDKs section](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_client-sdks_index)

## Main Considerations

### Server side API

Several approaches exists:

- Call Nuxeo REST API

    - Using the Java / Python / Javascript clients
    - Raw REST API

- Handle asynchronous processing

    - Using the [Bulk Action Framework](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_bulk-action-framework_index)
    - Using the `@Async` adapter


Challenges to address:

- Authentication
- Handling errors and availability
- Asynchronous and Callback system

### Client side API

Approaches:

- Nuxeo Javascript Client
- Reusable UI blocks (Using WebComponents or Nuxeo Elements)

## Links

Here are the links of the most useful documentation pages:

- [Nuxeo REST API Web Adapter](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_rest-api-web-adapters_index)
- [Nuxeo REST API Enrichers](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_content-enrichers_index)
- [Nuxeo Extended Fields](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_document-json-extended-fields_index)

!!! Tip
    **Hyland University:** Don't forget to take the developer learning plan, available in Hyland University (**Home** > **Getting Started** > **Learning Plans**)


## Typical Features Set of an Integration

### Authentication

- Replace the default basic authentication with one of the Nuxeo supported authentication protocols
- Understand the authentication chain principles

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Feature</th>
<th>Guidelines</th>
</tr>
</thead>
<tbody>
<tr>
<td>Connect to Nuxeo</td>
<td>Use <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_oauth2-endpoint_index">OAuth 2 Authentication</a> protocol.</td>
</tr>
</tbody>
</table>

### Browsing

- Understand hidden in navigation and folderish facets

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Feature</th>
<th>Guidelines</th>
</tr>
</thead>
<tbody>
<tr>
<td>Navigate the folder structure</td>
<td>Use the <a href="https://github.com/nuxeo/nuxeo/blob/master/modules/platform/nuxeo-platform-default-config/src/main/resources/OSGI-INF/pageprovider-contrib.xml"><code>tree_children</code></a> page provider to implement the browsing capability.</td>
</tr>
<tr>
<td>Display thumbnails</td>
<td><ul><li>If you need to display a listing with thumbnails, use the thumbnail enricher in the previous request to the <code>tree_children</code> page provider. That way you don&#x27;t need to do as many queries as there are thumbnails to display. You get the thumbnail URL for each document within one call.</li> <li>Also, use the <code>@rendition</code> web adapter with the thumbnail attribute value.</li></ul></td>
</tr>
<tr>
<td>Implement sort and filter</td>
<td>Defined in the <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_page-providers_index">page provider</a> definition</td>
</tr>
<tr>
<td>Implement lazy scrolling</td>
<td>If using the Nuxeo UI element <a href="https://www.webcomponents.org/element/nuxeo/nuxeo-ui-elements/elements/nuxeo-data-table#property-paginable"><code>nuxeo-data-table</code></a>, then <code>paginable</code> attribute must be set to <code>true</code> (default value).</td>
</tr>
</tbody>
</table>

### Implement a Breadcrumb

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Feature</th>
<th>Guidelines</th>
</tr>
</thead>
<tbody>
<tr>
<td>Get all parents for a given document.</td>
<td>Use the <code>breadcrumb</code> content enricher.</td>
</tr>
</tbody>
</table>

### Document Management

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Feature</th>
<th>Guidelines</th>
</tr>
</thead>
<tbody>
<tr>
<td>Create a document with metadata</td>
<td><ul><li>Use the <a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_document-id-endpoint_index">Document ID</a> endpoint</li> <li>Use the <code>Document.Create</code> automation operation</li></ul></td>
</tr>
<tr>
<td>Display first name, last name, email</td>
<td><ul><li>Use extended fields (<code>fetch.document=dc:creator</code> for example) so as to get all the information on the <code>tree_children</code> call.</li> <li>Use the <code>userprofile</code> web adapter to get DOB, phone number and avatar of current user.</li></ul></td>
</tr>
<tr>
<td>Version management</td>
<td><ul><li>Use the <code>Document.Version</code> automation operation.</li> <li>Use the <code>X-Versioning-Option</code> HTTP header with major or minor value to version a document with the PUT method on the Document ID./li&gt;</li></ul></td>
</tr>
</tbody>
</table>

### File Management

- Understand [batch upload endpoints](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_batch-upload-endpoint_index) and the [file manager](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_file-manager_index) service.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Feature</th>
<th>Guidelines</th>
</tr>
</thead>
<tbody>
<tr>
<td>Import files</td>
<td><ul><li>Use the <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_batch-upload-endpoint_index">batch upload endpoint</a>.</li> <li>Use the <code>Blob.AttachOnDocument</code> automation operation.</li></ul></td>
</tr>
<tr>
<td>Download the file</td>
<td>Use the Nuxeo REST API Web Adapter <code>@blob</code> (<code>/api/v1/id/{docId}/@blob/{xpath}</code>)</td>
</tr>
<tr>
<td>Update the file of a document</td>
<td>Use the batch upload endpoint and a PUT method on the Document ID endpoint</td>
</tr>
<tr>
<td>Handle additional attachment</td>
<td><ul><li>Make sure your document type has the files schema (to have attachments)</li> <li>Use the batch upload endpoint and a PUT method on the Document ID endpoint, on the file:files XPATH</li> <li>Use the <code>BlobHolder.AttachOnCurrentDocument</code> automation operation</li></ul></td>
</tr>
</tbody>
</table>

### Search

- Leverage aggregates
- Leverage quick filters
- Saved searches

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Feature</th>
<th>Guidelines</th>
</tr>
</thead>
<tbody>
<tr>
<td>Perform standard searches</td>
<td>Use default Nuxeo advanced search page provider <a href="https://explorer.nuxeo.com/nuxeo/site/distribution/server-10.10/viewExtensionPoint/org.nuxeo.ecm.platform.query.api.PageProviderService--providers"><code>default_search</code></a></td>
</tr>
<tr>
<td>Highlight search results</td>
<td>Use the <code>highlight</code> enricher</td>
</tr>
</tbody>
</table>

### Previewing Content

- Choose the correct rendition depending on the mime type

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Feature</th>
<th>Guidelines</th>
</tr>
</thead>
<tbody>
<tr>
<td>Use the Nuxeo element to display the document preview.</td>
<td>Use the <code>nuxeo-document-viewer</code> element as it adapts the suitable viewer according to the mime-type of the file (PDF viewer for Office documents, HTML5 viewer for videos, etc.).</td>
</tr>
</tbody>
</table>

### Display Metadata

- Content enrichers to add more information on a single document request

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Feature</th>
<th>Guidelines</th>
</tr>
</thead>
<tbody>
<tr>
<td>Use special HTTP header to retrieve the metadata you need.</td>
<td>Use the <code>properties</code> HTTP header.</td>
</tr>
<tr>
<td>View properties with a UI element.</td>
<td>Use the metadata layout element to display the document metadata of your document type, defined in Nuxeo Studio.</td>
</tr>
</tbody>
</table>

### Edit Metadata

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Feature</th>
<th>Guidelines</th>
</tr>
</thead>
<tbody>
<tr>
<td>Edit properties with the REST API</td>
<td><ul><li>Use PUT method on the <a href="https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_document-id-endpoint_index">Document ID</a> endpoint.</li> <li>Use the <code>Document.SetProperties</code> automation operation.</li></ul></td>
</tr>
<tr>
<td>Edit properties with a UI element.</td>
<td>Use the <a href="https://university.hyland.com/courses/e4040">edit layout element</a> to edit visually the document metadata of your document type, defined in Nuxeo Studio.</td>
</tr>
</tbody>
</table>

### Display Document History

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Feature</th>
<th>Guidelines</th>
</tr>
</thead>
<tbody>
<tr>
<td>View the document history with the REST API</td>
<td>Use the <code>@audit</code> web adapter or use the <a href="https://explorer.nuxeo.com/nuxeo/site/distribution/server-10.10/viewComponent/org.nuxeo.ecm.platform.audit.PageProviderservice.contrib"><code>DOCUMENT_HISTORY_PROVIDER</code></a> page provider</td>
</tr>
<tr>
<td>View the document history with a UI element.</td>
<td>Use the Nuxeo UI Element <code>nuxeo-document-history.html</code> to display the document history.</td>
</tr>
</tbody>
</table>

### Display Conversions

- Discover the [conversion service](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_conversion_index)

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Feature</th>
<th>Guidelines</th>
</tr>
</thead>
<tbody>
<tr>
<td>Display the rendition you need.</td>
<td>Use the <code>@rendition</code> web adapter.</td>
</tr>
</tbody>
</table>

## Going Further

In some cases, you may also need to add your custom Java code to your plugin, to add a new REST API endpoint , a new listener, a new callback API etc. To do so, please refer to the [Nuxeo CLI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-cli_index) documentation.
