---
"ft:title": "REST API Web Adapters"
"ft:originId": "nuxeo_nxdoc_rest-api-web-adapters_index"
---
<!-- source: nxdoc\rest-api-web-adapters\index.html -->

## Adapters and REST Resources

WebEngine, the Jakarta-RS Server used to serve the REST API, offers WebAdapters for the Document Model. The REST API leverages this concept to expose adapters on top of the Document REST endpoint.

A WebAdapter is a URL segment starting with `@` which transforms the input resource so as to return another resource. The idea is to have a URL pointing to a Document and use the adapter to convert the Document into something else before the result is returned. The general syntax is:

```
http://NUXEO_SERVER/nuxeo/api/v1/id/{docId}/@adapter/{parameters}

http://NUXEO_SERVER/nuxeo/api/v1/path/{documentPath}/@adapter/{parameters}
```

!!! Note
    The notion of adapter precedes the concept of [Content Enricher](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_content-enrichers_index). Some of the adapters presented here could be replaced by Content Enrichers.


## Simple Document Adapters

Default adapters provided by default.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Adapter</th>
<th>Usage and sample URL</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>@acl</strong></td>
<td>Returns the ACLs of the target Document</td>
</tr>
<tr>
<td></td>
<td><code>/api/v1/id/{docId}/@acl</code></td>
</tr>
</tbody>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>@annotation</strong></th>
<th>Returns annotations corresponding to the target Document and specific blob property</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td><code>/api/v1/id/{docId}/@annotation?xpath=file:content</code></td>
</tr>
</tbody>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>@audit</strong></th>
<th>Returns audit trail records corresponding to the target Document</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td><code>/api/v1/id/{docId}/@audit</code></td>
</tr>
</tbody>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>@blob</strong></th>
<th>Returns the Blob corresponding to the Document attribute matching the XPath parameter</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td><code>/api/v1/id/{docId}/@blob/{xpath}</code></td>
</tr>
</tbody>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>@children</strong></th>
<th>Returns children of the target Document<br> Query parameters (optional) are by default:<br> <code>page:0</code><br> <code>pageSize:50</code><br> <code>maxResult:nolimit</code></th>
</tr>
</thead>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>@comment</strong></th>
<th>Returns comments corresponding to the target Document</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td><code>/api/v1/id/{docId}/@comment</code></td>
</tr>
</tbody>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>@convert</strong></th>
<th>Returns the conversion of a blob<br> Query parameters (must use one):<br> <code>converter</code><br> <code>type</code><br> <code>format</code></th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td><code>/api/v1/id/{docId}/@convert?format=pdf</code></td>
</tr>
</tbody>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>@emptyWithDefault</strong></th>
<th>Returns an empty document initialized with default properties. <br> The target document acts as the parent of the empty document. <br> Query parameters: <br> <code>type</code>: required, type of the empty document.<br> <code>name</code>: optional, name of the empty document. <br> <br> Note that calling <code>emptyWithDefault</code> adapter triggers the <code>emptyDocumentModelCreated</code> core event, so the returned empty document will have all properties set by listeners listening to <code>emptyDocumentModelCreated</code> as well.</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td><code>/api/v1/id/{docId}/@emptyWithDefault?type=File&amp;name=test</code></td>
</tr>
</tbody>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>@pp</strong></th>
<th>Returns the result of the query corresponding to the named PageProvider. The target Document is used to provide the parameters of the PageProvider (<em>SearchDocumentModel</em>).</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td><code>/api/v1/id/{docId}/@pp/{pageProviderName}</code></td>
</tr>
</tbody>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>@preferences</strong></th>
<th>Returns the current user&#x27;s <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_user-preferences-endpoint_index">preferences for the target Document</a>.</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td><code>/api/v1/id/{docId}/@preferences</code></td>
</tr>
</tbody>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>@rendition</strong></th>
<th>Returns the renditions of a blob</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td><code>/api/v1/id/{docId}/@rendition/{renditionName}</code></td>
</tr>
</tbody>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>@search</strong></th>
<th>Returns paged results of the query (full-text or NXQL)<br> Query parameters (optional) are by default:<br> <code>orderBy:dc:title</code><br> <code>page:0</code><br> <code>pageSize:50</code><br> <code>maxResult:nolimit</code></th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td><code>/api/v1/path/{docId}/@search?fullText=nuxeo&amp;orderBy=dc:title</code> <code>/api/v1/path/{pathOfTheDoc}/@search?query=SELECT * FROM File</code></td>
</tr>
</tbody>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>@task</strong></th>
<th>Returns the task instance you have permission to see</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td><code>/api/v1/id/{docId}/@task</code></td>
</tr>
</tbody>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>@workflow</strong></th>
<th>Returns workflow instances launched by current user</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td><code>/api/v1/id/{docId}/@workflow</code></td>
</tr>
</tbody>
</table>

## Group Adapters

Default adapters provided by default.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>@users</strong></th>
<th>Returns the member users of a group</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td><code>/api/v1/group/{groupId}/@users</code></td>
</tr>
</tbody>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>@groups</strong></th>
<th>Returns the member groups of a group</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td><code>/api/v1/group/{groupId}/@groups</code></td>
</tr>
</tbody>
</table>

## Custom Adapters

You can contribute new WebAdapters using WebEngine.

Alternatively, use the `@bo` WebAdapter to leverage standard Nuxeo DocumentModelAdapters which you can define with the [adapter extension point](http://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewExtensionPoint/org.nuxeo.ecm.core.api.DocumentAdapterService--adapters).

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>@bo</strong></th>
<th>Specify the custom adapter you wish to use</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td><code>/api/v1/id/{docId}/@bo/{documentAdapterName}</code></td>
</tr>
</tbody>
</table>

Or use the `@op` adapter to access operations.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>@op</strong></th>
<th>Pipe document as input for an operation or automation chain</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td><code>/api/v1/id/{docId}/@op/{OperationName}</code> <br> <code>/api/v1/path/{pathOfTheDoc}/@op/Chain.{myChain}</code></td>
</tr>
</tbody>
</table>

## Piping

Adapters can be chained: the result of one adapter becomes the input of the next one.

Here is an example :

Sample URL

```
/api/v1/id/{docId}/@blob/file:content/@op/Blob.ToPDF
```

## Examples

### Getting the Children of a Given Document - @children

Example

```
GET http://NUXEO_SERVER/nuxeo/site/api/v1/path/{pathOfTheDoc}/@children?currentPageIndex=0&pagesize=20&maxResults=100
```

Response

```
{
  "entity-type": "documents",
  "isPaginable": true,
  "resultsCount": 1,
  "pageSize": 50,
  "maxPageSize": 1000,
  "currentPageSize": 1,
  "currentPageIndex": 0,
  "numberOfPages": 1,
  "isPreviousPageAvailable": false,
  "isNextPageAvailable": false,
  "isLastPageAvailable": false,
  "isSortable": true,
  "hasError": false,
  "errorMessage": null,
  "totalSize": 1,
  "pageIndex": 0,
  "pageCount": 1,
  "entries": [{
    "entity-type": "document",
    "repository": "default",
    "uid": "0178eb31-b1ca-49af-86b0-ff59d671dc91",
    "path": "/default-domain",
    "type": "Domain",
    "state": "project",
    "parentRef": "6db16630-9e06-42ba-8ce2-e5a0f14e9ee7",
    "isCheckedOut": true,
    "isVersion": false,
    "isProxy": false,
    "changeToken": "1481174085000",
    "title": "Domain",
    "lastModified": "2016-12-08T05:14:45.00Z",
    "facets": ["Folderish", "SuperSpace", "NotCollectionMember"]
  }]
}
```

### Searching Documents - @search

**Full-Text Search**

```
GET http://NUXEO_SERVER/nuxeo/site/api/v1/path/{pathOfTheDoc}/@search?fullText=nuxeo&orderBy=dc:title
```

Response Example

```
{
  "entity-type": "documents",
  "isPaginable": true,
  "resultsCount": 2,
  "pageSize": 50,
  "maxPageSize": 0,
  "currentPageSize": 2,
  "currentPageIndex": 0,
  "numberOfPages": 1,
  "isPreviousPageAvailable": false,
  "isNextPageAvailable": false,
  "isLastPageAvailable": false,
  "isSortable": true,
  "hasError": false,
  "errorMessage": null,
  "totalSize": 2,
  "pageIndex": 0,
  "pageCount": 1,
  "entries": [{
    "entity-type": "document",
    "repository": "default",
    "uid": "7808880b-9a2d-4f91-89d8-1bc49f6ba526",
    "path": "/default-domain/templates/customerReferenceDOCX",
    "type": "TemplateSource",
    "state": "project",
    "parentRef": "6ef6675e-4ec8-4484-88f6-62651c7311ad",
    "isCheckedOut": true,
    "changeToken": "1430295774263",
    "title": "Customer reference using Word template",
    "lastModified": "2015-04-29T08:22:54.26Z",
    "facets": [
      "Versionable",
      "Commentable",
      "HasRelatedText",
      "Thumbnail",
      "Downloadable",
      "Template"
    ]
  }, {
    "entity-type": "document",
    "repository": "default",
    "uid": "fd63af66-07d4-4430-8b13-f17c25d2513a",
    "path": "/default-domain/templates/interventionStatement",
    "type": "TemplateSource",
    "state": "project",
    "parentRef": "6ef6675e-4ec8-4484-88f6-62651c7311ad",
    "isCheckedOut": true,
    "changeToken": "1430295774052",
    "title": "Delivery Statement",
    "lastModified": "2015-04-29T08:22:54.05Z",
    "facets": [
      "Versionable",
      "Commentable",
      "HasRelatedText",
      "Thumbnail",
      "Downloadable",
      "Template"
    ]
  }]
}
```

If the pointed resource is not a Folder, then the search is issued from the parent document.

**NXQL Search**

You can also make some direct NXQL queries with this endpoint, like this:

GET Request Body

```
GET http://NUXEO_SERVER/nuxeo/site/api/v1/path/{pathOfTheDoc}/@search?query=SELECT * FROM File
```

Response Example

```
{
  "entity-type": "documents",
  "isPaginable": true,
  "resultsCount": 4,
  "pageSize": 50,
  "maxPageSize": 0,
  "currentPageSize": 4,
  "currentPageIndex": 0,
  "numberOfPages": 1,
  "isPreviousPageAvailable": false,
  "isNextPageAvailable": false,
  "isLastPageAvailable": false,
  "isSortable": true,
  "hasError": false,
  "errorMessage": null,
  "totalSize": 4,
  "pageIndex": 0,
  "pageCount": 1,
  "entries": [{
    "entity-type": "document",
    "repository": "default",
    "uid": "38723e10-80f8-477d-bb5e-6dcd9cf76f9f",
    "path": "/default-domain/workspaces/templatesamples/intervention",
    "type": "InterventionStatement",
    "state": "project",
    "parentRef": "a05f7f31-6727-48db-b8d9-a89023135867",
    "isCheckedOut": true,
    "changeToken": "1430295774082",
    "title": "Sample Intervention Statement",
    "lastModified": "2015-04-29T08:22:54.08Z",
    "facets": [
      "Versionable",
      "Publishable",
      "Commentable",
      "TemplateBased",
      "HasRelatedText",
      "Downloadable"
    ]
  }, {
    "entity-type": "document",
    "repository": "default",
    "uid": "489819bd-f265-47a6-931a-236cd55f97ec",
    "path": "/default-domain/workspaces/templatesamples/spec",
    "type": "File",
    "state": "project",
    "parentRef": "a05f7f31-6727-48db-b8d9-a89023135867",
    "isCheckedOut": true,
    "changeToken": "1430295774195",
    "title": "Spec",
    "lastModified": "2015-04-29T08:22:54.19Z",
    "facets": [
      "Versionable",
      "Publishable",
      "Commentable",
      "TemplateBased",
      "HasRelatedText",
      "Thumbnail",
      "Downloadable"
    ]
  }]
}
```

### Getting Annotations - @annotation

Create annotation

```
POST http://NUXEO_SERVER/nuxeo/site/api/v1/path/{pathOfTheDoc}/@annotation
{
  "entity-type": "annotation",
  "id": "ID",
  "documentId": "DOC_ID",
  "xpath": "file:content",
  "entity": "ENTITY"
}
```

Get annotation

```
GET http://NUXEO_SERVER/nuxeo/site/api/v1/path/{pathOfTheDoc}/@annotation/{annotationId}
```

Get annotations

```
GET http://NUXEO_SERVER/nuxeo/site/api/v1/path/{pathOfTheDoc}/@annotation?xpath=file:content
```

Update annotation

```
PUT http://NUXEO_SERVER/nuxeo/site/api/v1/path/{pathOfTheDoc}/@annotation
{
  "entity-type": "annotation",
  "entity": "ENTITY"
}
```

Delete annotation

```
DELETE http://NUXEO_SERVER/nuxeo/site/api/v1/path/{pathOfTheDoc}/@annotation/{annotationId}
```

### Getting a Business Object

GET Request Body

```
GET http://NUXEO_SERVER/nuxeo/site/api/v1/path/{pathOfTheDoc}/@bo/BusinessBeanAdapter
```

Response

```
{
  "entity-type": "BusinessBeanAdapter",
  "id": "37b1502b-26ff-430f-9f20-4bd0d803191e",
  "type": "Domain",
  "title": "Default domain",
  "description": ""
}
```

### Updating a Business Object

To update a business object, send a `PUT` request on the business object resource with its content data:

PUT Request Body

```
PUT http://NUXEO_SERVER/nuxeo/site/api/v1/path/{pathOfTheDoc}/@bo/BusinessBeanAdapter
{
  "entity-type": "BusinessBeanAdapter",
  "value": {
    "id": "37b1502b-26ff-430f-9f20-4bd0d803191e",
    "type": "Domain",
    "title": "Default domain",
    "description": "My new description"
  }
}
```

### Creating a Business Object

To create a business object, issue a `POST` on the object resource with the name of the newly created document:

POST Request Body

```
POST http://NUXEO_SERVER/nuxeo/site/api/v1/path/{pathOfTheDoc}/@bo/BusinessBeanAdapter/{newName}
{
  "entity-type": "BusinessBeanAdapter",
  "value": {
    "type": "Note",
    "title": "A sample note",
    "description": "",
    "note": "The content of my note",
  }
}
```

### Bridging Operations and Automation Chains

Sample POST Request Body

```
POST http://NUXEO_SERVER/nuxeo/site/api/v1/path/{pathOfTheDoc}/@op/{myOperation}
{
  "params": {
    "opParam": "value"
  }
}
```

The response will depend on the result of the automation chain.

Sample POST Request Body on a Document

```
POST http://NUXEO_SERVER/nuxeo/site/api/v1/path/{pathOfTheDoc}/@op/Chain.{myChain}
{
  "params": {
    "chainParam": "value"
  }
}
```

Sample POST Request Body on a List of Documents

```
POST http://NUXEO_SERVER/nuxeo/site/api/v1/path/{pathOfTheFolder}/@children/@op/Chain.myChain
{
  "params": {
    "chainParam": "value"
  }
}
```

Pay attention to the fact that document list adapters are paged. That means that the chain will run on all documents of the current page.

### Contributing A Web Adapter

Not completely satisfied with what's on offer? See how to [contribute a web adapter](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_howto-contribute-to-the-rest-api_index)!

**Related Documentation**

- WebEngine (Jakarta-RS)
- [REST API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_rest-api_index)
- [HOWTO: Contribute to the REST API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_howto-contribute-to-the-rest-api_index)
- [Content Enricher](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_content-enrichers_index)
