---
"ft:title": "LTS 2021.21 / LTS 2021-HF21"
"ft:originId": "nuxeo_nxdoc_2021_nuxeo-server-release-notes-2021-21_index"
---
<!-- source: nxdoc\2021\nuxeo-server-release-notes-2021-21\index.html -->

## What's New in LTS 2021.21 / LTS 2021-HF21

### Major Bug Fixes

#### Fix Elasticsearch Indexing of Property 'ecm:proxyTargetId' for Proxies

The property 'ecm:proxyTargetId' is indexed in Elasticsearch for proxies.

&#8594; More on JIRA ticket [NXP-31005](https://jira.nuxeo.com/browse/NXP-31005)

#### Expose nuxeo-core-binarymanager-s3 Test Jar from Distribution

`S3BlobProviderFeature` is now accessible from external bundle by importing `nuxeo-core-binarymanager-s3` test jar

&#8594; More on JIRA ticket [NXP-30993](https://jira.nuxeo.com/browse/NXP-30993)

#### Unable to View Documents after Indexing with elasticsearch.manageAlias.enabled=true

The Elasticsearch alias is correctly propagated when doing a full reindex with manageAlias=true.

&#8594; More on JIRA ticket [NXP-30944](https://jira.nuxeo.com/browse/NXP-30944)

#### Fix Parent Workflow Abandon Process

A workflow can now be canceled after one of its subworkflow has been canceled

&#8594; More on JIRA ticket [NXP-30926](https://jira.nuxeo.com/browse/NXP-30926)

## Learn More

[More information about released changes and fixed bugs](https://jira.nuxeo.com/secure/ReleaseNote.jspa?projectId=10011&version=21683) is available in our bug tracking tool.
