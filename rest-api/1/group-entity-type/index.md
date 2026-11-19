---
"ft:title": "Group"
"ft:originId": "nuxeo_rest-api_1_group-entity-type_index"
---
<!-- source: rest-api\1\group-entity-type\index.html -->

Representation of a [Group](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_administration_index).

## Resource Representation

```
{
  "entity-type": "group",
  "id": string,
  "properties": object,
  "memberUsers": [
    string
  ],
  "memberGroups": [
    string
  ],
  "parentGroups": [
    string
  ],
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
<td>The entity type name. Value: the fixed string <code>&quot;group&quot;</code>.</td>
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
<td>A collection of key-value pairs of group properties.</td>
<td></td>
</tr>
<tr>
<td><strong>memberUsers[]</strong></td>
<td><strong>list</strong></td>
<td>The list of group member user ids, if the fetch property <code>memberUsers</code> is set.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>memberGroups[]</strong></td>
<td><strong>list</strong></td>
<td>The list of group member group ids, if the fetch property <code>memberGroups</code> is set.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>parentGroups[]</strong></td>
<td><strong>list</strong></td>
<td>The list of group parent group ids, if the fetch property <code>parentGroups</code> is set.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>contextParameters</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs filled by enabled enrichers.</td>
<td>Optional</td>
</tr>
</tbody>
</table>
