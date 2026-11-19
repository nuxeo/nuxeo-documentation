---
"ft:title": "Workflow and Task Resource Endpoints"
"ft:originId": "nuxeo_nxdoc_1010_workflow-task-endpoints_index"
---
<!-- source: nxdoc\1010\workflow-task-endpoints\index.html -->

## Endpoints

### Workflow

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Path</th>
<th>Endpoint</th>
</tr>
</thead>
<tbody>
<tr>
<td>GET <code>/api/v1/workflow</code></td>
<td>Gets workflow instances launched by current user</td>
</tr>
<tr>
<td>GET <code>/api/v1/workflow/{workflowId}</code></td>
<td>Finds workflow instance by its ID</td>
</tr>
<tr>
<td>GET <code>/api/v1/workflow/{workflowInstanceId}/graph</code></td>
<td>Gets JSON serialization of workflow instance graph</td>
</tr>
<tr>
<td>GET <code>/api/v1/id/{docId}/@workflow</code></td>
<td>Gets workflow instances launched on given document</td>
</tr>
<tr>
<td>GET <code>/api/v1/path/{docPath}/@workflow</code></td>
<td>Gets workflow instances launched on given document</td>
</tr>
<tr>
<td>POST <code>/api/v1/id/workflow</code></td>
<td>Starts workflow instance</td>
</tr>
<tr>
<td>POST <code>/api/v1/id/{docId}/@workflow</code></td>
<td>Starts workflow instance on given document</td>
</tr>
<tr>
<td>POST <code>/api/v1/path/{docPath}/@workflow</code></td>
<td>Starts workflow instance on given document</td>
</tr>
<tr>
<td>DELETE <code>/api/v1/path/workflow/{workflowInstanceId}</code></td>
<td>Deletes workflow instance by its ID</td>
</tr>
</tbody>
</table>

### Task

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Path</th>
<th>Endpoint</th>
</tr>
</thead>
<tbody>
<tr>
<td>GET <code>/api/v1/task</code></td>
<td>Queries tasks by user and workflow IDs</td>
</tr>
<tr>
<td>GET <code>/api/v1/task/{taskId}</code></td>
<td>Gets task by its ID</td>
</tr>
<tr>
<td>GET <code>/api/v1/id/{docId}/@task</code></td>
<td>Lists tasks of given document</td>
</tr>
<tr>
<td>GET <code>/api/v1/path/{docPath}/@task</code></td>
<td>Lists tasks of given document</td>
</tr>
<tr>
<td>PUT <code>/api/v1/task/{taskId}/{action}</code></td>
<td>Completes task</td>
</tr>
<tr>
<td>PUT <code>/api/v1/task/{taskId}/reassign</code></td>
<td>Reassigns task</td>
</tr>
<tr>
<td>PUT <code>/api/v1/task/{taskId}/delegate</code></td>
<td>Delegates task</td>
</tr>
</tbody>
</table>

### Workflow Model

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Path</th>
<th>Endpoint</th>
</tr>
</thead>
<tbody>
<tr>
<td>GET <code>/api/v1/workflowModel/{modelName}</code></td>
<td>Finds workflow model by name</td>
</tr>
<tr>
<td>GET <code>/api/v1/workflowModel/{modelName}/graph</code></td>
<td>Gets JSON serialization of workflow model graph</td>
</tr>
<tr>
<td>GET <code>/api/v1/workflowModel</code></td>
<td>Gets workflow models</td>
</tr>
</tbody>
</table>

## Task Extended Fields

You can use [the following fetch properties](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_document-json-extended-fields_index) to resolve some fields when retrieving tasks:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Fetch Property</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>targetDocumentIds</code></td>
<td>Resolves the document targeted by the task</td>
</tr>
<tr>
<td><code>actors</code></td>
<td>Resolves the actors of a task</td>
</tr>
</tbody>
</table>

Example:

```
curl -X GET 'http://localhost:8080/nuxeo/api/v1/task?userId={userId}' -H 'X-NXfetch.task: targetDocumentIds,actors' -u user:password
```

## Parallel Review Example

Below is an example of how to start a Parallel Review Workflow and complete it with Nuxeo REST API.

1. To start a parallel review on a given document, POST to the workflow endpoint or the workflow [adapter](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_rest-api-web-adapters_index):

        POST http://NUXEO_SERVER/nuxeo/api/v1/id/{documentId}/@workflow
        {
            "entity-type":"workflow",
            "workflowModelName":"ParallelDocumentReview",
            "attachedDocumentIds":["{documentId}"]
        }

    A workflow object is returned with the `workflowId`, which can be used later. Each workflow is composed of a set of tasks which must be completed in order for the workflow to change its state and eventually come to an end.

2. For each step, retrieve the respective task from the server, either via the `task` endpoint or `task` adapter.

        GET http://NUXEO_SERVER/nuxeo/api/v1/id/{documentId}/@task?userId={userId}&workflowInstanceId={workflowId}&workflowModelName=ParallelDocumentReview

    A task object is returned, with the respective `taskId`. In our case, the first step would return a Choose Participants task, where the user that started the workflow must choose the participants involved in the review. The task can then be completed with a PUT request to the `task` endpoint, the respective action being supplied at the end of the path.

3. To start the review, use the `start_review` action in the request.

        PUT http://NUXEO_SERVER/nuxeo/api/v1/task/{taskId}/start_review
        {
            "entity-type":"task",
            "id":"{taskId}",
            "variables":{
                "comment":{initial_comment},
                "participants":”{userIds}”,
                "end_date":”{end_date}”
            }
        }

    Here, the `initial_comment`, `userIds`, and `end_date` variables must be supplied by the user, and `userIds` must be a string encoding an array containing the IDs of the participants. Supposing only John was selected for the review, `userIds` would be represented as `"[\"John\"]"`. The next task prompts the user to Approve, Reject or take No Action (N/A) in the review, and optionally leave a comment.

4. The review could be approved via the following request:

        PUT http://NUXEO_SERVER/nuxeo/api/v1/task/{taskId}/approve
        {
            "entity-type":"task",
            "id":"{taskId}",
            "comment":"{comment}"
        }

    The next task requires the user to Validate or Reject the review, depending on the feedback provided by other participants. Completing this task will bring the workflow to an end.

5. Validating the review can be done as follows:

        PUT http://NUXEO_SERVER/nuxeo/api/v1/task/{taskId}/validate
        {
            "entity-type":"task",
            "id":"{taskId}",
            "comment":"{comment}"
        }


## Learn More

- Test these endpoints on your local instance with [Nuxeo API Playground](http://nuxeo.github.io/api-playground/) (see documentation to configure your local instance).
- Checkout the Nuxeo REST API explorer of your instance at `http://NUXEO_SERVER/nuxeo/api/v1/doc`.
- A client sample [nuxeo-travel-expenses](https://github.com/nuxeo/nuxeo-travel-expenses) based on Web Components and [Polymer](https://www.polymer-project.org) demonstrates how to use the workflow REST API.

**Related Documentation**

- [Workflow documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_workflow_index)
- [REST API Web Adapters](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_rest-api-web-adapters_index)
- [REST API Entity Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_rest-api-entity-types_index)
