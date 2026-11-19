---
"ft:title": "Entity Types"
"ft:originId": "nuxeo_rest-api_1_entity-types_index"
---
<!-- source: rest-api\1\entity-types\index.html -->

The Nuxeo REST API manages different entity types that define the resource representation managed by the endpoints.

## General Resource Representation

### Single Entity

```
{
  "entity-type": string,
  "properties": object,
  "contextParameters": object,
  ...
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
<td>The entity type name.</td>
<td></td>
</tr>
<tr>
<td><strong>properties</strong></td>
<td><strong>object</strong></td>
<td>A collection of key-value pairs of properties.</td>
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

### List Entity

```
{
  "entity-type": string,
  "entries": [
    entity
  ],
  "contextParameters": object,
  ...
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
<td>The entity type name.</td>
<td></td>
</tr>
<tr>
<td><strong>entries[]</strong></td>
<td><strong>list</strong></td>
<td>The list of entities.</td>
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

### Paginable Entity

```
{
  "entity-type": string,
  "entries": [
    entity
  ],
  "isPaginable": boolean,
  "resultsCount", long,
  "pageSize", long,
  "maxPageSize", long,
  "resultsCountLimit", long,
  "currentPageSize": long,
  "currentPageIndex": long,
  "currentPageOffset": long,
  "numberOfPages": long,
  "isPreviousPageAvailable": boolean,
  "isNextPageAvailable": boolean,
  "isLastPageAvailable": boolean,
  "isSortable": boolean,
  "hasError": boolean,
  "errorMessage": boolean,
  "totalSize": long,
  "pageIndex": long,
  "pageCount": long,
  "aggregations": object,
  "quickFilters": [
    {
      "name": string,
      "active": boolean
    }
  ],
  "contextParameters": object,
  ...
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
<td>The entity type name.</td>
<td></td>
</tr>
<tr>
<td><strong>entries[]</strong></td>
<td><strong>list</strong></td>
<td>The list of entities.</td>
<td></td>
</tr>
<tr>
<td><strong>isPaginable</strong></td>
<td><strong>boolean</strong></td>
<td>Whether the entity is paginable. Value: the fixed boolean value <code>true</code>.</td>
<td></td>
</tr>
<tr>
<td><strong>resultsCount</strong></td>
<td><strong>long</strong></td>
<td>The total number of results.</td>
<td></td>
</tr>
<tr>
<td><strong>pageSize</strong></td>
<td><strong>long</strong></td>
<td>The number of results per page.</td>
<td></td>
</tr>
<tr>
<td><strong>maxPageSize</strong></td>
<td><strong>long</strong></td>
<td>The max number of results per page.</td>
<td></td>
</tr>
<tr>
<td><strong>resultsCountLimit</strong></td>
<td><strong>long</strong></td>
<td>The limit of the number of results beyond which the page provider may not be able to compute.</td>
<td></td>
</tr>
<tr>
<td><strong>currentPageSize</strong></td>
<td><strong>long</strong></td>
<td>The number of entities.</td>
<td></td>
</tr>
<tr>
<td><strong>currentPageIndex</strong></td>
<td><strong>long</strong></td>
<td>The current page index as a zero-based integer.</td>
<td></td>
</tr>
<tr>
<td><strong>currentPageOffset</strong></td>
<td><strong>long</strong></td>
<td>The offset of the first element as a zero-based integer.</td>
<td></td>
</tr>
<tr>
<td><strong>numberOfPages</strong></td>
<td><strong>long</strong></td>
<td>The total number of pages or 0 if unknown.</td>
<td></td>
</tr>
<tr>
<td><strong>isPreviousPageAvailable</strong></td>
<td><strong>boolean</strong></td>
<td>Whether a previous page is available.</td>
<td></td>
</tr>
<tr>
<td><strong>isNextPageAvailable</strong></td>
<td><strong>boolean</strong></td>
<td>Whether a next page is available.</td>
<td></td>
</tr>
<tr>
<td><strong>isLastPageAvailable</strong></td>
<td><strong>boolean</strong></td>
<td>Whether the last page can be reached.</td>
<td></td>
</tr>
<tr>
<td><strong>isSortable</strong></td>
<td><strong>boolean</strong></td>
<td>Whether the page provider is sortable.</td>
<td></td>
</tr>
<tr>
<td><strong>hasError</strong></td>
<td><strong>boolean</strong></td>
<td>Whether there was an error while getting the entities.</td>
<td></td>
</tr>
<tr>
<td><strong>errorMessage</strong></td>
<td><strong>string</strong></td>
<td>The error message.</td>
<td></td>
</tr>
<tr>
<td><strong>aggregations</strong></td>
<td><strong>object</strong></td>
<td>The aggregates, if any. See &quot;page-provider-aggregates&quot;</td>
<td>Optional</td>
</tr>
<tr>
<td><strong>quickFilters[]</strong></td>
<td><strong>list</strong></td>
<td>The list of quick filters.</td>
<td></td>
</tr>
<tr>
<td><strong>quickFilters[].name</strong></td>
<td><strong>string</strong></td>
<td>The name of the quick filter.</td>
<td></td>
</tr>
<tr>
<td><strong>quickFilters[].active</strong></td>
<td><strong>boolean</strong></td>
<td>Whether the quick filter is active.</td>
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

### Error

The Nuxeo REST API communicates error messages through standard HTTP status codes paired with exception details.

```
{
  "entity-type": "exception",
  "status": long,
  "message": string,
  "stacktrace": string,
  "exception": object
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
<td>The entity type name. Value: the fixed string value <code>exception</code>.</td>
<td></td>
</tr>
<tr>
<td><strong>status</strong></td>
<td><strong>long</strong></td>
<td>The error HTTP status code.</td>
<td></td>
</tr>
<tr>
<td><strong>message</strong></td>
<td><strong>string</strong></td>
<td>A human-readable message about the error.</td>
<td></td>
</tr>
<tr>
<td><strong>stacktrace</strong></td>
<td><strong>string</strong></td>
<td>The entire stack trace in one string.<!--
TODO See error handling page
--></td>
<td>Optional</td>
</tr>
<tr>
<td><strong>exception</strong></td>
<td><strong>string</strong></td>
<td>The entire stack trace wrapped into a nested object.<!--
TODO See error handling page
--></td>
<td>Optional</td>
</tr>
</tbody>
</table>

<!--
## Enrichment

### Enrichers

### Fetch Properties

### Translated Properties
-->
