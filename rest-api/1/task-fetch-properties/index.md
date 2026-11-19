---
"ft:title": "Task Fetch Properties"
"ft:originId": "nuxeo_rest-api_1_task-fetch-properties_index"
---
<!-- source: rest-api\1\task-fetch-properties\index.html -->

## workflowInitiator

Fetch the `workflowInitiator` task property as a [User entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_user-entity-type_index).

**Example**

```
GET https://NUXEO_SERVER/nuxeo/api/v1/task/TASK_ID
fetch.task: workflowInitiator
```

## targetDocumentIds

Fetch the `targetDocumentIds` task property as a list of [Document entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_document-entity-type_index).

**Example**

```
GET https://NUXEO_SERVER/nuxeo/api/v1/task/TASK_ID
fetch.task: targetDocumentIds
```

## actors

Fetch the `actors` and `delegatedActors` task properties as lists of [User entity](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_user-entity-type_index).

**Example**

```
GET https://NUXEO_SERVER/nuxeo/api/v1/task/TASK_ID
fetch.task: actors
```
