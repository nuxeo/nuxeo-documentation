---
"ft:title": "Document Path"
"ft:originId": "nuxeo_rest-api_1_document-path-endpoint_index"
---
<!-- source: rest-api\1\document-path-endpoint\index.html -->

Document CRUD based on a document path.

## Create a Document

```
POST /path/PARENT_DOC_PATH
```

### Path Parameters

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Parameter Name</th>
<th>Value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>PARENT_DOC_PATH</strong></td>
<td><strong>string</strong></td>
<td>The parent document path.</td>
</tr>
</tbody>
</table>

### Request Body

Supply a [document entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_document-entity-type_index) representing the document to create with the following properties:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property Name</th>
<th>Value</th>
<th>Description</th>
<th>Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>entity-type</strong></td>
<td><strong>string</strong></td>
<td>Value: the fixed string <code>&quot;document&quot;</code>.</td>
<td></td>
</tr>
<tr>
<td><strong>name</strong></td>
<td><strong>string</strong></td>
<td>The document name, used as path segment.</td>
<td></td>
</tr>
<tr>
<td><strong>type</strong></td>
<td><strong>string</strong></td>
<td>The document type.</td>
<td></td>
</tr>
<tr>
<td><strong>properties</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs of document properties to set.</td>
<td>Optional</td>
</tr>
</tbody>
</table>

!!! Tip
    You don't need to specify the `uid` property since the server will create a document id. It will be part of the response body of a GET request on the created document.


### Response

If successful, returns a [document entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_document-entity-type_index) representing the created document.

### Status Codes

- 201 *Created* - Success.
- 404 *Not Found* - Document with the given `PARENT_DOC_PATH` path parameter not found.

## Get a Document

```
GET /path/DOC_PATH
```

### Path Parameters

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Parameter Name</th>
<th>Value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>DOC_PATH</strong></td>
<td><strong>string</strong></td>
<td>The document path.</td>
</tr>
</tbody>
</table>

### Response

If successful, returns a [document entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_document-entity-type_index) representing the document with the given `DOC_PATH` path parameter.

### Status Codes

- 200 *OK* - Success.
- 404 *Not Found* - Document with the given `DOC_PATH` path parameter not found.

## Update a Document

```
PUT /path/DOC_PATH
```

### Path Parameters

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Parameter Name</th>
<th>Value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>DOC_PATH</strong></td>
<td><strong>string</strong></td>
<td>The document path.</td>
</tr>
</tbody>
</table>

### Request Body

Supply a [document entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_document-entity-type_index) representing the document to update with the following properties:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property Name</th>
<th>Value</th>
<th>Description</th>
<th>Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>entity-type</strong></td>
<td><strong>string</strong></td>
<td>Value: the fixed string <code>&quot;document&quot;</code>.</td>
<td></td>
</tr>
<tr>
<td><strong>properties</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs of document properties to update.</td>
<td>Optional</td>
</tr>
</tbody>
</table>

!!! Tip
    The `uid` property is not required but is accepted by the server. This is useful since it is part of the response body of a GET request, which you might want to reuse as a base request body for a PUT request by adapting only the properties to update.


### Response

If successful, returns a [document entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_document-entity-type_index) representing the updated document.

### Status Codes

- 20O *OK* - Success.
- 404 *Not Found* - Document with the given `DOC_PATH` path parameter not found.

## Delete a Document

```
DELETE /path/DOC_PATH
```

### Path Parameters

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Parameter Name</th>
<th>Value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>DOC_PATH</strong></td>
<td><strong>string</strong></td>
<td>The document path.</td>
</tr>
</tbody>
</table>

### Response

If successful, deletes the document with the given `DOC_PATH` path parameter.

!!! Caution
    This request performs a **permanent delete**, it doesn't put the document in the trash.


### Status Codes

- 204 *No Content* - Success.
- 404 *Not Found* - Document with the given `DOC_PATH` path parameter not found.
