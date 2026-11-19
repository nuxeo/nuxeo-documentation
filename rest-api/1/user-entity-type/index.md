---
"ft:title": "User"
"ft:originId": "nuxeo_rest-api_1_user-entity-type_index"
---
<!-- source: rest-api\1\user-entity-type\index.html -->

Representation of a [User](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_administration_index).

## Resource Representation

```
{
  "entity-type": "user",
  "id": string,
  "properties": object,
  "extendedGroups": [
    {
      "name": string,
      "label": string,
      "url": string
    }
  ],
  "isAdministrator": boolean,
  "isAnonymous": boolean,
  "contextParameters": object
}
```

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Property Name</strong></th>
<th><strong>Value</strong></th>
<th><strong>Description</strong></th>
<th><strong>Notes</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>entity-type</strong></td>
<td><strong>string</strong></td>
<td>The entity type name. Value: the fixed string <code>&quot;user&quot;</code>.</td>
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
<td>A collection of key-value pairs of user properties.</td>
<td></td>
</tr>
<tr>
<td><strong>extendedGroups[]</strong></td>
<td><strong>list</strong></td>
<td>The list of user groups.</td>
<td></td>
</tr>
<tr>
<td><strong>extendedGroups[].name</strong></td>
<td><strong>string</strong></td>
<td>The group name.</td>
<td></td>
</tr>
<tr>
<td><strong>extendedGroups[].label</strong></td>
<td><strong>string</strong></td>
<td>The group label.</td>
<td></td>
</tr>
<tr>
<td><strong>extendedGroups[].url</strong></td>
<td><strong>string</strong></td>
<td>The group resource URL.</td>
<td></td>
</tr>
<tr>
<td><strong>isAdministrator</strong></td>
<td><strong>boolean</strong></td>
<td>Whether the user is an administrator.</td>
<td></td>
</tr>
<tr>
<td><strong>isAnonymous</strong></td>
<td><strong>boolean</strong></td>
<td>Whether the user is anonymous.</td>
<td></td>
</tr>
<tr>
<td><strong>contextParameters</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs filled by enabled enrichers.</td>
<td>Optional</td>
</tr>
</tbody>
</table>
