---
"ft:title": "Directory"
"ft:originId": "nuxeo_rest-api_1_directory-endpoint_index"
---
<!-- source: rest-api\1\directory-endpoint\index.html -->

## Get All Directories

```
GET /directory
```

### Response

If successful, returns a collection of [directory entities](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_directory-entity-type_index) containing all the directories contributed to the Nuxeo Server.

### Status Codes

- 200 *OK* - Success.

## Get a Directory's Entries

```
GET /directory/DIRECTORY_ID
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
<td><strong>DIRECTORY_ID</strong></td>
<td><strong>string</strong></td>
<td>The directory id.</td>
</tr>
</tbody>
</table>

### Response

If successful, returns a collection of [directory entry entities](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_directory-entry-entity-type_index) containing all the entries of the directory with the given `DIRECTORY_ID` path parameter.

### Status Codes

- 200 *OK* - Success.
- 204 *Not Found* - Directory with the given `DIRECTORY_ID` path parameter not found.

## Create a Directory Entry

```
POST /directory/DIRECTORY_ID/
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
<td><strong>DIRECTORY_ID</strong></td>
<td><strong>string</strong></td>
<td>The directory id.</td>
</tr>
</tbody>
</table>

### Request Body

Supply a [directory entry entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_directory-entry-entity-type_index) representing the directory entry to create with the following properties:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property Name</th>
<th>Value</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>entity-type</strong></td>
<td><strong>string</strong></td>
<td>Value: the fixed string <code>&quot;directoryEntry&quot;</code>.</td>
</tr>
<tr>
<td><strong>directoryName</strong></td>
<td><strong>string</strong></td>
<td>The directory name.</td>
</tr>
<tr>
<td><strong>properties</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs of directory entry properties to set.</td>
</tr>
<tr>
<td><strong>properties.id</strong></td>
<td><strong>string</strong></td>
<td>The directory entry id.</td>
</tr>
</tbody>
</table>

### Response

If successful, returns a [directory entry entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_directory-entry-entity-type_index) representing the created directory entry.

### Status Codes

- 201 *Created* - Success.
- 404 *Not Found* - Directory with the given `DIRECTORY_ID` path parameter not found.
- 500 *Internal Server Error* - Directory with the given `directoryName` property not found or directory entry with the given `properties.id` property exists.

## Get a Directory Entry

```
GET /directory/DIRECTORY_ID/ENTRY_ID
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
<td><strong>DIRECTORY_ID</strong></td>
<td><strong>string</strong></td>
<td>The directory id.</td>
</tr>
<tr>
<td><strong>ENTRY_ID</strong></td>
<td><strong>string</strong></td>
<td>The directory entry id.</td>
</tr>
</tbody>
</table>

### Response

If successful, returns a [directory entry entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_directory-entry-entity-type_index) representing the directory entry with the given `ENTRY_ID` path parameter in the directory with the given `DIRECTORY_ID` path parameter.

### Status Codes

- 200 *OK* - Success.
- 404 *Not Found* - Directory with the given `DIRECTORY_ID` path parameter or directory entry with the given `ENTRY_ID` path parameter not found.

## Update a Directory Entry

```
PUT  /directory/DIRECTORY_ID/ENTRY_ID
```

### Path Parameters

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Parameter Name</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>DIRECTORY_ID</strong></td>
<td><strong>string</strong></td>
<td>The directory id.</td>
</tr>
<tr>
<td><strong>ENTRY_ID</strong></td>
<td><strong>string</strong></td>
<td>The directory entry id.</td>
</tr>
</tbody>
</table>

### Request Body

Supply a [directory entry entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_directory-entry-entity-type_index) representing the directory entry to update with the following properties:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property Name</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>entity-type</strong></td>
<td><strong>string</strong></td>
<td>Value: the fixed string <code>&quot;directoryEntry&quot;</code>.</td>
</tr>
<tr>
<td><strong>directoryName</strong></td>
<td><strong>string</strong></td>
<td>The directory name.</td>
</tr>
<tr>
<td><strong>id</strong></td>
<td><strong>string</strong></td>
<td>The directory entry id.</td>
</tr>
<tr>
<td><strong>properties</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs of directory entry properties to update.</td>
</tr>
</tbody>
</table>

### Response

If successful, returns a [directory entry entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_directory-entry-entity-type_index) representing the updated directory entry.

### Status Codes

- 200 *OK* - Success.
- 404 *Not Found* - Directory with the given `DIRECTORY_ID` path parameter or directory entry with the given `ENTRY_ID` path parameter not found.
- 500 *Internal Server Error* - Directory with the given `directoryName` property not found or directory entry with the given `properties.id` not found.

## Delete a Directory Entry

```
DELETE /directory/DIRECTORY_ID/ENTRY_ID
```

### Path Parameters

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Parameter Name</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>DIRECTORY_ID</strong></td>
<td><strong>string</strong></td>
<td>The directory id.</td>
</tr>
<tr>
<td><strong>ENTRY_ID</strong></td>
<td><strong>string</strong></td>
<td>The directory entry id.</td>
</tr>
</tbody>
</table>

### Response

If successful, removes the directory entry with the given `ENTRY_ID` path parameter from the directory with the given `DIRECTORY_ID` path paramater.

### Status Codes

- 204 *No Content* - Success.
- 404 *Not Found* - Directory with the given `DIRECTORY_ID` path parameter or directory entry with the given `ENTRY_ID` path parameter not found.
