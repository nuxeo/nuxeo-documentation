---
"ft:title": "Document"
"ft:originId": "nuxeo_rest-api_1_document-entity-type_index"
---
<!-- source: rest-api\1\document-entity-type\index.html -->

Representation of a Document.

## Resource Representation

```
{
  "entity-type": "document",
  "repository": string,
  "uid": string,
  "path": string,
  "type": string,
  "state": string,
  "parentRef": string,
  "isCheckedOut": boolean,
  "isVersion": boolean,
  "isProxy": boolean,
  "proxyTargetId": string,
  "versionableId": string,
  "changeToken": string,
  "isTrashed": boolean,
  "title": string,
  "versionLabel": string,
  "lockOwner": string,
  "lockCreated": string,
  "lastModified": datetime,
  "properties": object,
  "facets": [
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
<td>The entity type name. Value: the fixed string <code>&quot;document&quot;</code>.</td>
<td></td>
</tr>
<tr>
<td><strong>repository</strong></td>
<td><strong>string</strong></td>
<td>The document repository name.</td>
<td></td>
</tr>
<tr>
<td><strong>uid</strong></td>
<td><strong>string</strong></td>
<td>The document id.</td>
<td></td>
</tr>
<tr>
<td><strong>path</strong></td>
<td><strong>string</strong></td>
<td>The document path.</td>
<td></td>
</tr>
<tr>
<td><strong>type</strong></td>
<td><strong>string</strong></td>
<td>The document type.</td>
<td></td>
</tr>
<tr>
<td><strong>state</strong></td>
<td><strong>string</strong></td>
<td>The document life cyle state.</td>
<td></td>
</tr>
<tr>
<td><strong>parentRef</strong></td>
<td><strong>string</strong></td>
<td>The document parent id.</td>
<td></td>
</tr>
<tr>
<td><strong>isCheckedOut</strong></td>
<td><strong>boolean</strong></td>
<td>Whether the document is checked out.</td>
<td></td>
</tr>
<tr>
<td><strong>isVersion</strong></td>
<td><strong>boolean</strong></td>
<td>Whether the document is a version.</td>
<td></td>
</tr>
<tr>
<td><strong>isProxy</strong></td>
<td><strong>boolean</strong></td>
<td>Whether the document is a proxy.</td>
<td></td>
</tr>
<tr>
<td><strong>proxyTargetId</strong></td>
<td><strong>string</strong></td>
<td>The proxy source document id.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>versionableId</strong></td>
<td><strong>string</strong></td>
<td>The document version series id.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>changeToken</strong></td>
<td><strong>string</strong></td>
<td>The document current change token.</td>
<td></td>
</tr>
<tr>
<td><strong>isTrashed</strong></td>
<td><strong>boolean</strong></td>
<td>Whether the document is trashed.</td>
<td></td>
</tr>
<tr>
<td><strong>title</strong></td>
<td><strong>string</strong></td>
<td>The document title.</td>
<td></td>
</tr>
<tr>
<td><strong>versionLabel</strong></td>
<td><strong>string</strong></td>
<td>The document version label.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>lockOwner</strong></td>
<td><strong>string</strong></td>
<td>The lock owner.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>lockCreated</strong></td>
<td><strong>datetime</strong></td>
<td>The lock creation date (ISO 8601 date-time).</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>lastModified</strong></td>
<td><strong>datetime</strong></td>
<td>The last time the document was modified (ISO 8601 date-time). Uses <code>dc:modified</code>.</td>
<td></td>
</tr>
<tr>
<td><strong>properties</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs of document properties.</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>facets[]</strong></td>
<td><strong>list</strong></td>
<td>The document facets.</td>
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
