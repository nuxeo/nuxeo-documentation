---
"ft:title": "LTS 2021.18 / LTS 2021-HF18"
"ft:originId": "nuxeo_nxdoc_2021_nuxeo-server-release-notes-2021-18_index"
---
<!-- source: nxdoc\2021\nuxeo-server-release-notes-2021-18\index.html -->

## What's New in LTS 2021.18 / LTS 2021-HF18

### Nuxeo Server

#### Tomcat to 9.0.60

The Nuxeo Platform now relies on Tomcat 9.0.60.

&#8594; More on JIRA ticket [NXP-30934](https://jira.nuxeo.com/browse/NXP-30934)

### Core Storage

#### MakeBlob Computation Should Be Resilient to Unknown Command or Status

MakeBlob computation is more resilient to unknown command or status.

&#8594; More on JIRA ticket [NXP-30918](https://jira.nuxeo.com/browse/NXP-30918)

#### Manually Handle Transaction in OperationContext

An option is available on OperationContext to disable the transaction management in order to let this responsibility to the caller.

&#8594; More on JIRA ticket [NXP-30897](https://jira.nuxeo.com/browse/NXP-30897)

#### Fix Kafka Duplicate Processing Due to Incomplete Rebalance

Avoid duplicate processing when Kafka rebalancing is incomplete

&#8594; More on JIRA ticket [NXP-29208](https://jira.nuxeo.com/browse/NXP-29208)

### Major Bug Fixes

#### Fix Bulk Edit Behavior Depending on Permission

Error on some document doesn't rollback changes done on other in the same batch during bulk edit.

&#8594; More on JIRA ticket [NXP-30855](https://jira.nuxeo.com/browse/NXP-30855)

#### Add DownloadBlobGuard to VCS

DownloadBlobGuard can also be enabled to prevent binary data from being full text indexed in VCS too

&#8594; More on JIRA ticket [NXP-30931](https://jira.nuxeo.com/browse/NXP-30931)

## Learn More

[More information about released changes and fixed bugs](https://jira.nuxeo.com/secure/ReleaseNote.jspa?projectId=10011&version=21631) is available in our bug tracking tool.
