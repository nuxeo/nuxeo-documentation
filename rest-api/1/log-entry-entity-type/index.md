---
"ft:title": "Log Entry"
"ft:originId": "nuxeo_rest-api_1_log-entry-entity-type_index"
---
<!-- source: rest-api\1\log-entry-entity-type\index.html -->

Representation of a Log Entry.

## Resource Representation

```
{
  "entity-type": "logEntry",
  "id": long,
  "category": string,
  "principalName": string,
  "comment": string,
  "docLifeCycle": string,
  "docPath": string,
  "docType": string,
  "docUUID": string,
  "eventId": string,
  "repositoryId": string,
  "eventDate": datetime,
  "logDate": datetime,
  "extended": object,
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
<td>The entity type name. Value: the fixed string <code>&quot;logEntry&quot;</code>.</td>
<td></td>
</tr>
<tr>
<td><strong>id</strong></td>
<td><strong>long</strong></td>
<td>The log entry id.</td>
<td></td>
</tr>
<tr>
<td><strong>category</strong></td>
<td><strong>string</strong></td>
<td>The log entry category id.</td>
<td></td>
</tr>
<tr>
<td><strong>principalName</strong></td>
<td><strong>string</strong></td>
<td>The log entry user.</td>
<td></td>
</tr>
<tr>
<td><strong>comment</strong></td>
<td><strong>string</strong></td>
<td>The log entry comment.</td>
<td></td>
</tr>
<tr>
<td><strong>docLifeCycle</strong></td>
<td><strong>string</strong></td>
<td>The log entry related document life cycle state.</td>
<td></td>
</tr>
<tr>
<td><strong>docPath</strong></td>
<td><strong>string</strong></td>
<td>The log entry related document path.</td>
<td></td>
</tr>
<tr>
<td><strong>docType</strong></td>
<td><strong>string</strong></td>
<td>The log entry related document type.</td>
<td></td>
</tr>
<tr>
<td><strong>docUUID</strong></td>
<td><strong>string</strong></td>
<td>The log entry relted document id.</td>
<td></td>
</tr>
<tr>
<td><strong>eventId</strong></td>
<td><strong>string</strong></td>
<td>The log entry event id.</td>
<td></td>
</tr>
<tr>
<td><strong>repositoryId</strong></td>
<td><strong>string</strong></td>
<td>The log entry repository name.</td>
<td></td>
</tr>
<tr>
<td><strong>eventDate</strong></td>
<td><strong>datetime</strong></td>
<td>The log entry event date (ISO 8601 date-time).</td>
<td></td>
</tr>
<tr>
<td><strong>logDate</strong></td>
<td><strong>datetime</strong></td>
<td>The log entry insertion date (ISO 8601 date-time).</td>
<td></td>
</tr>
<tr>
<td><strong>extended</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs of extended information.</td>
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
