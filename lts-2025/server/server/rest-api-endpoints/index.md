---
"ft:title": "REST API Endpoints"
"ft:originId": "nuxeo_nxdoc_rest-api-endpoints_index"
---
<!-- source: nxdoc\rest-api-endpoints\index.html -->

Nuxeo REST API provides many document-oriented endpoints, but also allows you to customize your own.

Here are the endpoints provided by Nuxeo:

## Resources Endpoints

Perform CRUD operations on Nuxeo resources in REST style. The following resources are exposed:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Documents</strong></th>
<th><code>/nuxeo/api/v1/id/{docId}</code> <code>/nuxeo/api/v1/path/{path}</code></th>
<th>CRUD on documents including paginated search (See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_document-resources-endpoints_index">Document Resources Endpoints</a>)</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Users</strong></td>
<td><code>/nuxeo/api/v1/user/{userId}</code></td>
<td>CRUD on users</td>
</tr>
<tr>
<td><strong>Groups</strong></td>
<td><code>/nuxeo/api/v1/group/{groupId}</code></td>
<td>CRUD on user groups</td>
</tr>
<tr>
<td><strong>Directories</strong></td>
<td><code>/nuxeo/api/v1/directory/{directoryId}</code></td>
<td>CRUD on directories</td>
</tr>
<tr>
<td><strong>Document Type, Schema and Facet definitions</strong></td>
<td><code>/nuxeo/api/v1/config/types/{type}</code><br> <code>/nuxeo/api/v1/config/schemas/{schema}</code><br> <code>/nuxeo/api/v1/config/facets/{facet}</code></td>
<td>Remote introspection of the repository structure, automated form generation, etc. See <a href="https://jira.nuxeo.com/browse/NXP-14114">ticket NXP-14114</a> for more information.</td>
</tr>
<tr>
<td><strong>Search</strong></td>
<td><code>/nuxeo/api/v1/search/lang</code><br> <code>/nuxeo/api/v1/search/pp</code><br> <code>/nuxeo/api/v1/search/saved</code></td>
<td>Perform search by query or page provider, store search and reproduce it later. See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_search-endpoints_index">Search Resource Endpoint</a> for more information.</td>
</tr>
<tr>
<td><strong>OAuth2</strong></td>
<td><code>/nuxeo/api/v1/oauth2/provider</code><br> <code>/nuxeo/api/v1/oauth2/client</code><br> <code>/nuxeo/api/v1/oauth2/token</code></td>
<td>CRUD on OAuth2 providers, clients and tokens. See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_oauth2-endpoint_index">OAuth2 Resource Endpoint</a> for more information.</td>
</tr>
<tr>
<td><strong>User Preferences</strong></td>
<td><code>/nuxeo/api/v1/me/preferences/{preferenceKey}</code></td>
<td>CRUD on <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_user-preferences-endpoint_index">Global User&#x27;s Preferences</a>.</td>
</tr>
<tr>
<td><strong>Workflows and Tasks</strong></td>
<td><code>/nuxeo/api/v1/workflow/{workflowId}</code><br> <code>/nuxeo/api/v1/task/{taskId}</code></td>
<td>See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_workflow-task-endpoints_index">Workflow and Task Resources Endpoints</a> for more information.</td>
</tr>
<tr>
<td><strong>Batch Upload</strong></td>
<td><code>/nuxeo/api/v1/upload/{batchId}</code></td>
<td>Upload a set of files before using them in a transactional operation. See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_batch-upload-endpoint_index">Batch Upload Endpoint</a> for more information.</td>
</tr>
</tbody>
</table>

## Command Endpoint

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Command Endpoint</strong></th>
<th><code>/nuxeo/api/v1/automation/{operationId}</code></th>
<th>Call an operation or chain of operations deployed on the server. See <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_command-endpoint_index">Command Resource Endpoint</a> for more information.</th>
</tr>
</thead>
</table>

The [Command Resource Endpoint](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_command-endpoint_index) calls a "command" (an operation or chain of operations) deployed on the server. This is the primary way of exposing the platform services remotely. [All operations](http://nuxeo.github.io/api-playground/#/commands) from the [Automation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_content-automation-concepts_index) module are exposed, offering more than 100 commands to remotely process resources.

The framework makes it easy to [add new custom Java operations](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_contributing-an-operation_index) to complete the API if you're missing a web-service. You can also [chain operations server-side using Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-create-an-automation-chain_index), in order to expose a coarse-grained API that fits your business logic, without any development.

## Capability Endpoint

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong>Capability Endpoint</strong></th>
<th><code>/nuxeo/api/v1/capabilities</code></th>
<th>Get the server capabilities.</th>
</tr>
</thead>
</table>

This endpoints returns the server capabilities.

```
curl -u Administrator:Administrator \
http://localhost:8080/nuxeo/api/v1/capabilities
```

```
{
  "entity-type" : "capabilities",
  "cluster" : {
    "enabled" : false,
    "nodeId" : "347729645706513753"
  },
  "repository" : {
    "default" : {
        "queryBlobKeys" : false
    }
  },
  "server" : {
    "distributionName" : "lts",
    "distributionServer" : "tomcat",
    "distributionVersion" : "2021.39.3"
  }
}
```

## Customizing Nuxeo REST API

Not completely satisfied with what's on offer? See how to [contribute a REST API endpoint](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_howto-contribute-to-the-rest-api_index)!
