---
"ft:title": "Document Resource Endpoints"
"ft:originId": "nuxeo_nxdoc_2023_document-resources-endpoints_index"
---
<!-- source: nxdoc\2023\document-resources-endpoints\index.html -->

Here are some examples of the id and Path endpoints.

## id Endpoint

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Path</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>GET <code>/api/v1/id/{idOfTheDoc}</code></td>
<td>Finds a document by its id</td>
</tr>
<tr>
<td>PUT <code>/api/v1/id/{idOfTheDoc}</code></td>
<td>Updates a document by its id</td>
</tr>
<tr>
<td>POST <code>/api/v1/id/{idOfTheDoc}</code></td>
<td>Creates a document by its parent id</td>
</tr>
<tr>
<td>DELETE <code>/api/v1/id/{idOfTheDoc}</code></td>
<td>Deletes a document by its id</td>
</tr>
<tr>
<td>GET <code>/api/v1/repo/{repoId}/id/{docId}</code></td>
<td>Find a document by its id in a specific repository</td>
</tr>
<tr>
<td>PUT <code>/api/v1/repo/{repoId}/id/{docId}</code></td>
<td>Updates a document by its id in a specific repository</td>
</tr>
<tr>
<td>POST <code>/api/v1/repo/{repoId}/id/{docId}</code></td>
<td>Updates a document by its id in a specific repository</td>
</tr>
<tr>
<td>DELETE <code>/api/v1/repo/{repoId}/id/{docId}</code></td>
<td>Deletes a document by its id in a specific repository</td>
</tr>
</tbody>
</table>

### Properties

In addition to the `docId` and `repoId` parameters, the `id` endpoint accepts the definition of a `document` object. See the page [REST API Entity Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_rest-api-entity-types_index) and the examples below.

## Path Endpoint

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Path</th>
<th>Endpoint</th>
</tr>
</thead>
<tbody>
<tr>
<td>GET <code>/api/v1/path/{docPath}</code></td>
<td>Finds a document by its path</td>
</tr>
<tr>
<td>PUT <code>/api/v1/path/{docPath}</code></td>
<td>Updates a document by its path</td>
</tr>
<tr>
<td>DELETE <code>/api/v1/path/{docPath}</code></td>
<td>Deletes a document by its path</td>
</tr>
<tr>
<td>POST <code>/api/v1/path/{docPath}</code></td>
<td>Creates a document by its parent path</td>
</tr>
<tr>
<td>GET <code>/api/v1/repo/{repoId}/path/{docPath}</code></td>
<td>Finds a document in a specific repository by its path</td>
</tr>
<tr>
<td>PUT <code>/api/v1/repo/{repoId}/path/{docPath}</code></td>
<td>Updates a document in a specific repository by its path</td>
</tr>
<tr>
<td>DELETE <code>/api/v1/repo/{repoId}/path/{docPath}</code></td>
<td>Deletes a document in a specific repository by its path</td>
</tr>
<tr>
<td>POST <code>/api/v1/repo/{repoId}/path/{docPath}</code></td>
<td>Creates a document in a specific repository by its parent path</td>
</tr>
</tbody>
</table>

### Properties

The `path` endpoint only takes the `docPath` and `repoId` parameters. It can however be leveraged with web adapters such as `@children`, `@search`, `@bo`. See [REST API Web Adapters](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_rest-api-web-adapters_index) for more detailed information.

## Examples

### Creating a Document

To create a new document under the current resource, send a POST request with the following data:

```
POST http://NUXEO_SERVER/nuxeo/api/v1/id/{idOfParentDoc}
{
    "entity-type": "document",
    "name":"newDoc",
    "type": "File",
    "properties": {
        "dc:title": "The new document",
        "dc:description": "Created via a very cool and easy REST API",
        "common:icon": "/icons/file.gif",
        "common:icon-expanded": null,
        "common:size": null
    }
}
```

In this case, the ID of the document is the parent document's ID, and the `name` property in the entity stands for the name of the newly created document. You don't need to specify a UID since the session will create one for you. It will be returned in the response.

### Updating a Document

To update a document, use PUT on the document resource and pass a reduced version of the [entity type content](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_rest-api-entity-types_index) as data. You could pass the full set of data but it's not mandatory.

PUT Request

```
    PUT http://NUXEO_SERVER/nuxeo/api/v1/id/{idOfTheDoc}
    {
        "entity-type": "document",
        "uid": "37b1502b-26ff-430f-9f20-4bd0d803191e",
        "properties": {
            "dc:title": "The new title",
            "dc:description": "Updated via a very cool and easy REST API",
            "common:icon": "/icons/file.gif",
            "common:icon-expanded": null,
            "common:size": null
        }
    }
```

The `uid` property is not mandatory but is accepted by the server as it is part of the GET response.

### Deleting a Document

```
DELETE http://NUXEO_SERVER/nuxeo/api/v1/id/{idOfTheDoc}
```

## Learn More

- Test these endpoints on your local instance with [Nuxeo API Playground](http://nuxeo.github.io/api-playground/) (see documentation to configure your local instance).
- Checkout the Nuxeo REST API explorer of your instance at `http://NUXEO_SERVER/nuxeo/api/v1/doc`.

**Related Documentation**

- [REST API Entity Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_rest-api-entity-types_index)
- [REST API Web Adapters](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_rest-api-web-adapters_index)
