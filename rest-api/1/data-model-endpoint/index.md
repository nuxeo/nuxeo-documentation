---
"ft:title": "Data Model"
"ft:originId": "nuxeo_rest-api_1_data-model-endpoint_index"
---
<!-- source: rest-api\1\data-model-endpoint\index.html -->

Introspection of the facets, schemas and document types contributed to the Nuxeo Server.

## Get All Facets

```
GET /config/facets
```

### Response Body

If successful, returns a collection of facet entities containing all the facets contributed to the Nuxeo Server.

### Status Codes

- 200 *OK* - Success.

## Get a Facet

```
GET /config/facets/FACET_NAME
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
<td><strong>FACET_NAME</strong></td>
<td><strong>string</strong></td>
<td>The facet name.</td>
</tr>
</tbody>
</table>

### Response Body

If successful, returns a facet entity representing the facet with the given `FACET_NAME` path parameter.

### Status Codes

- 200 *OK* - Success.
- 204 *Not Found* - Facet with the given `FACET_NAME` path parameter not found.

## Get All Schemas

```
GET /config/schemas
```

### Response Body

If successful, returns a collection of schema entities containing all the schemas contributed to the Nuxeo Server.

### Status Codes

- 200 *OK* - Success.

## Get a Schema

```
GET /config/schemas/SCHEMA_NAME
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
<td><strong>SCHEMA_NAME</strong></td>
<td><strong>string</strong></td>
<td>The schema name.</td>
</tr>
</tbody>
</table>

### Response Body

If successful, returns a schema entity representing the schema with the given `SCHEMA_NAME` path parameter.

### Status Codes

- 200 *OK* - Success.
- 204 *Not Found* - Schema with the given `SCHEMA_NAME` path parameter not found.

## Get All Document Types

```
GET /config/types
```

### Response Body

If successful, returns a collection of document type entities containing all the document types contributed to the Nuxeo Server. <!-- // TODO: also returns schemas -->

### Status Codes

- 200 *OK* - Success.

## Get a Document Type

```
GET /config/types/DOC_TYPE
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
<td><strong>DOC_TYPE</strong></td>
<td><strong>string</strong></td>
<td>The document type name.</td>
</tr>
</tbody>
</table>

### Response Body

If successful, returns a document type entity representing the document type with the given `DOC_TYPE` path parameter.

### Status Codes

- 200 *OK* - Success.
- 204 *Not Found* - Document type with the given `DOC_TYPE` path parameter not found.
