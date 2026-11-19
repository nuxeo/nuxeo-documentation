---
"ft:title": "User"
"ft:originId": "nuxeo_rest-api_1_user-endpoint_index"
---
<!-- source: rest-api\1\user-endpoint\index.html -->

User CRUD.

## Create a User

```
POST /user
```

### Request Body

Supply a [user entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_user-entity-type_index) representing the user to create with the following properties:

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
<td>Value: the fixed string <code>&quot;user&quot;</code>.</td>
</tr>
<tr>
<td><strong>properties</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs of user properties to set.</td>
</tr>
<tr>
<td><strong>properties.username</strong></td>
<td><strong>string</strong></td>
<td>The user id.</td>
</tr>
</tbody>
</table>

<!--
TODO: replace **properties.username** by id when fixed on master, see https://jira.nuxeo.com/browse/NXP-27105
-->

### Response

If successful, returns a [user entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_user-entity-type_index) representing the created user.

### Status Codes

- 201 *Created* - Success.
- 409 *Conflict* - User with the given `properties.username` property exists.

## Get a User

```
GET /user/USER_ID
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
<td><strong>USER_ID</strong></td>
<td><strong>string</strong></td>
<td>The user id.</td>
</tr>
</tbody>
</table>

### Response

If successful, returns a [user entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_user-entity-type_index) representing the user with the given `USER_ID` path parameter.

### Status Codes

- 200 *OK* - Success.
- 404 *Not Found* - User with the given `USER_ID` path parameter not found.

## Update a User

```
PUT /user/USER_ID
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
<td><strong>USER_ID</strong></td>
<td><strong>string</strong></td>
<td>The user id.</td>
</tr>
</tbody>
</table>

### Request Body

Supply a [user entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_user-entity-type_index) representing the user to update with the following properties:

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
<td>Value: the fixed string <code>&quot;user&quot;</code>.</td>
<td></td>
</tr>
<tr>
<td><strong>id</strong></td>
<td><strong>string</strong></td>
<td>The user id.</td>
<td></td>
</tr>
<tr>
<td><strong>properties</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs of user properties to update.</td>
<td>Optional</td>
</tr>
</tbody>
</table>

### Response

If successful, returns a [user entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_user-entity-type_index) representing the updated user.

### Status Codes

- 200 *OK* - Success.
- 404 *Not Found* - User with the given `USER_ID` path parameter not found.
- 500 *Internal Server Error* - User with the given `id` property not found.

## Delete a User

```
DELETE /user/USER_ID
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
<td><strong>USER_ID</strong></td>
<td><strong>string</strong></td>
<td>The user id.</td>
</tr>
</tbody>
</table>

### Response

If successful, deletes the user with the given `USER_ID` path parameter.

### Status Codes

- 204 *No Content* - Success.
- 404 *Not Found* - User with the given `USER_ID` path parameter not found.

## Add a User to a Group

```
POST /user/USER_ID/group/GROUP_ID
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
<td><strong>USER_ID</strong></td>
<td><strong>string</strong></td>
<td>The user id.</td>
</tr>
<tr>
<td><strong>GROUP_ID</strong></td>
<td><strong>string</strong></td>
<td>The group id.</td>
</tr>
</tbody>
</table>

### Response

If successful, returns a [user entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_user-entity-type_index) representing the user with the given `USER_ID` path parameter added to the group with the given `GROUP_ID` path parameter.

### Status Codes

- 201 *Created* - Success.
- 404 *Not Found* - User with the given `USER_ID` path parameter or group with the given `GROUP_ID` path parameter not found.

## Remove a User from a Group

```
DELETE /user/USER_ID/group/GROUP_ID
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
<td><strong>USER_ID</strong></td>
<td><strong>string</strong></td>
<td>The user id.</td>
</tr>
<tr>
<td><strong>GROUP_ID</strong></td>
<td><strong>string</strong></td>
<td>The group id.</td>
</tr>
</tbody>
</table>

### Response

If successful, removes the user with the given `USER_ID` path parameter from the group with the given `GROUP_ID` path parameter.

### Status Codes

- 200 *OK* - Success.
- 404 *Not Found* - User with the given `USER_ID` path parameter or group with the given `GROUP_ID` path parameter not found.
