---
"ft:title": "Group"
"ft:originId": "nuxeo_rest-api_1_group-endpoint_index"
---
<!-- source: rest-api\1\group-endpoint\index.html -->

Group CRUD.

## Create a Group

```
POST /group
```

### Request Body

Supply a [group entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_group-entity-type_index) representing the group to create with the following properties:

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
<td>Value: the fixed string <code>&quot;group&quot;</code>.</td>
<td></td>
</tr>
<tr>
<td><strong>id</strong></td>
<td><strong>object</strong></td>
<td>The group id.</td>
<td></td>
</tr>
<tr>
<td><strong>properties</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs of group properties to set.</td>
<td>Optional</td>
</tr>
</tbody>
</table>

### Response

If successful, returns a [group entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_group-entity-type_index) representing the created group.

### Status Codes

- 201 *Created* - Success.
- 409 *Conflict* - Group with the given `id` property exists.

## Get a Group

```
GET /group/GROUP_ID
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
<td><strong>GROUP_ID</strong></td>
<td><strong>string</strong></td>
<td>The group id.</td>
</tr>
</tbody>
</table>

### Response

If successful, returns a [group entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_group-entity-type_index) representing the group with the given `GROUP_ID` path parameter.

### Status Codes

- 200 *OK* - Success.
- 404 *Not Found* - Group with the given `GROUP_ID` path parameter not found.

## Update a Group

```
PUT /group/GROUP_ID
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
<td><strong>GROUP_ID</strong></td>
<td><strong>string</strong></td>
<td>The group id.</td>
</tr>
</tbody>
</table>

### Request Body

Supply a [group entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_group-entity-type_index) representing the group to update with the following properties:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Property Name</th>
<th>Type</th>
<th>Description</th>
<th>Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>entity-type</strong></td>
<td><strong>string</strong></td>
<td>Value: the fixed string <code>&quot;group&quot;</code>.</td>
<td></td>
</tr>
<tr>
<td><strong>id</strong></td>
<td><strong>string</strong></td>
<td>The group id.</td>
<td></td>
</tr>
<tr>
<td><strong>properties</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs of group properties to update.</td>
<td>Optional</td>
</tr>
</tbody>
</table>

### Response

If successful, returns a [group entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_group-entity-type_index) representing the updated group.

### Status Codes

- 200 *OK* - Success.
- 404 *Not Found* - Group with the given `GROUP_ID` path parameter not found.
- 500 *Internal Server Error* - Group with the given `id` property not found.

## Delete a Group

```
DELETE /group/GROUP_ID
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
<td><strong>GROUP_ID</strong></td>
<td><strong>string</strong></td>
<td>The group id.</td>
</tr>
</tbody>
</table>

### Response

If successful, deletes the group with the given `GROUP_ID` path parameter.

### Status Codes

- 204 *No Content* - Success.
- 404 *Not Found* - User with the given `GROUP_ID` path parameter not found.

## Add a User to a Group

```
POST /group/GROUP_ID/user/USER_ID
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
<td><strong>GROUP_ID</strong></td>
<td><strong>string</strong></td>
<td>The group id.</td>
</tr>
<tr>
<td><strong>USER_ID</strong></td>
<td><strong>string</strong></td>
<td>The user id.</td>
</tr>
</tbody>
</table>

### Response

If successful, returns a [group entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_group-entity-type_index) representing the group with the given `GROUP_ID` path parameter to which was added the user with the given `USER_ID` path parameter.

### Status Codes

- 201 *Created* - Success.
- 404 *Not Found* - Group with the given `GROUP_ID` path parameter or user with the given `USER_ID` path parameter not found.

## Remove a User from a Group

```
DELETE /group/GROUP_ID/user/USER_ID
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
<td><strong>GROUP_ID</strong></td>
<td><strong>string</strong></td>
<td>The group id.</td>
</tr>
<tr>
<td><strong>USER_ID</strong></td>
<td><strong>string</strong></td>
<td>The user id.</td>
</tr>
</tbody>
</table>

### Response

If successful, removes the user with the given `USER_ID` path parameter from the group with the given `GROUP_ID` path parameter.

### Status Codes

- 200 *OK* - Success.
- 404 *Not Found* - Group with the given `GROUP_ID` path parameter or user with the given `USER_ID` path parameter not found.
