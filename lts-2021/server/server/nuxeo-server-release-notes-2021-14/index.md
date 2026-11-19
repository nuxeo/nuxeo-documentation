---
"ft:title": "LTS 2021.14 / LTS 2021-HF14"
"ft:originId": "nuxeo_nxdoc_2021_nuxeo-server-release-notes-2021-14_index"
---
<!-- source: nxdoc\2021\nuxeo-server-release-notes-2021-14\index.html -->

## What's New in LTS 2021.14 / LTS 2021-HF14

### Fix ES Manage Alias Feature in HF55 With MongoDB

ES manage alias feature works fine with MongoDB.

More on JIRA ticket [NXP-30755](https://jira.nuxeo.com/browse/NXP-30755)

### Allow S3 TransferManager ExecutorFactory ThreadPool Size to be Configurable

S3 TransferManager thread pool size is configurable.

More on JIRA ticket [NXP-30718](https://jira.nuxeo.com/browse/NXP-30718)

### Allow Access Token Expiration to Be Configurable

Access token expiration is configurable.

More on JIRA ticket [NXP-30717](https://jira.nuxeo.com/browse/NXP-30717)

### Fix Cursor Timeout During Binary Garbage Collection

A configuration parameter is added to disable cursor timeout during the orphan binary GC.

More on JIRA ticket [NXP-30714](https://jira.nuxeo.com/browse/NXP-30714)

### Fix Creation of Document via REST API When Providing String Value to Integer Property

An error is thrown if a value does not correspond to the property type at creation with a REST API call.

More on JIRA ticket [NXP-30680](https://jira.nuxeo.com/browse/NXP-30680)

### Avoid Avro MissingSchemaException When Updating Core Messages

Backward compatibility is added when avro codec was used.

More on JIRA ticket [NXP-30671](https://jira.nuxeo.com/browse/NXP-30671)

## Learn More

[More information about released changes and fixed bugs](https://jira.nuxeo.com/secure/ReleaseNote.jspa?projectId=10011&version=21567) is available in our bug tracking tool.
