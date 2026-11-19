---
"ft:title": "Directory Entry"
"ft:originId": "nuxeo_rest-api_1_directory-entry-entity-type_index"
---
<!-- source: rest-api\1\directory-entry-entity-type\index.html -->

Representation of a [Directory Entry](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_data-lists-and-directories_index).

## Resource Representation

```
{
  "entity-type": "directoryEntry",
  "directoryName": string,
  "id": string,
  "properties": object,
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
<td>The entity type name. Value: the fixed string <code>&quot;directoryEntry&quot;</code>.</td>
<td></td>
</tr>
<tr>
<td><strong>directoryName</strong></td>
<td><strong>string</strong></td>
<td>The directory name.</td>
<td></td>
</tr>
<tr>
<td><strong>id</strong></td>
<td><strong>string</strong></td>
<td>The directory entry id.</td>
<td></td>
</tr>
<tr>
<td><strong>properties</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs of directory entry properties.</td>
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
