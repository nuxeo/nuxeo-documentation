---
"ft:title": "ACLs"
"ft:originId": "nuxeo_rest-api_1_acls-entity-type_index"
---
<!-- source: rest-api\1\acls-entity-type\index.html -->

Representation of a list of [ACLs](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_acls_index) (Access Control List).

## Resource Representation

```
{
  "entity-type": "acls",
  "acls": [
    {
      "name": string,
      "ace": [
        {
          "id": string,
          "username": string,
          "permission": string,
          "granted": boolean,
          "creator": string,
          "begin": datetime,
          "end": datetime,
          "status":string
        }
      ]
    }
  ]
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
<td>The entity type name. Value: the fixed string <code>&quot;acls&quot;</code>.</td>
<td></td>
</tr>
<tr>
<td><strong>acls[]</strong></td>
<td><strong>list</strong></td>
<td>The list of ACLs (Access Control List).</td>
<td></td>
</tr>
<tr>
<td><strong>acls[].name</strong></td>
<td><strong>string</strong></td>
<td>The ACL name.</td>
<td></td>
</tr>
<tr>
<td><strong>acls[].ace[]</strong></td>
<td><strong>list</strong></td>
<td>The list of the ACL ACEs (Access Control Entry).</td>
<td></td>
</tr>
<tr>
<td><strong>acls[].ace[].id</strong></td>
<td><strong>string</strong></td>
<td>The ACE id.</td>
<td></td>
</tr>
<tr>
<td><strong>acls[].ace[].username</strong></td>
<td><strong>string</strong></td>
<td>The ACE username.</td>
<td></td>
</tr>
<tr>
<td><strong>acls[].ace[].permission</strong></td>
<td><strong>string</strong></td>
<td>The ACE permission.</td>
<td></td>
</tr>
<tr>
<td><strong>acls[].ace[].granted</strong></td>
<td><strong>boolean</strong></td>
<td>Whether the ACE is granted.</td>
<td></td>
</tr>
<tr>
<td><strong>acls[].ace[].creator</strong></td>
<td><strong>string</strong></td>
<td>The ACE creator.</td>
<td></td>
</tr>
<tr>
<td><strong>acls[].ace[].begin</strong></td>
<td><strong>datetime</strong></td>
<td>The ACE begin date (W3C date-time).</td>
<td></td>
</tr>
<tr>
<td><strong>acls[].ace[].end</strong></td>
<td><strong>datetime</strong></td>
<td>The ACE end date (W3C date-time).</td>
<td></td>
</tr>
<tr>
<td><strong>acls[].ace[].status</strong></td>
<td><strong>string</strong></td>
<td>The ACE status. Value: <code>pending</code>, <code>effective</code> or <code>archived</code>.</td>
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
