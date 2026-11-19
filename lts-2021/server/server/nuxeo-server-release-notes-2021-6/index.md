---
"ft:title": "LTS 2021.6 / LTS 2021-HF06"
"ft:originId": "nuxeo_nxdoc_2021_nuxeo-server-release-notes-2021-6_index"
---
<!-- source: nxdoc\2021\nuxeo-server-release-notes-2021-6\index.html -->

## What's New in LTS 2021.6 / LTS 2021-HF06

### Nuxeo Server

#### Packaging / Distribution / Installation

##### Tomcat 9.0.50 dev admin

The Nuxeo Platform now relies on Tomcat 9.0.50.

&#8594; More on JIRA ticket [NXP-30506](https://jira.nuxeo.com/browse/NXP-30506)

### Major Bug Fixes

#### Fix Temporary Blob Move to Transient Storage When Parent Folders Are Deleted by the Garbage Collector

Empty directories are no more deleted from transient stores.

&#8594; More on JIRA ticket [NXP-30465](https://jira.nuxeo.com/browse/NXP-30465)

#### Handle Permission Restriction in DocumentModelResolver

`DocumentModelResolver` computes the Document entity only if the Read permission is granted.

&#8594; More on JIRA ticket [NXP-30192](https://jira.nuxeo.com/browse/NXP-30192)

#### Azure - Fix "The specified block list is invalid" Error With Azure

The known issue with Azure storage where concurrent upload requests could produce the error "The specified block list is invalid" is now fixed.

&#8594; More on JIRA ticket [NXP-30465](https://jira.nuxeo.com/browse/NXP-30465)

## Learn More

[More information about released changes and fixed bugs](https://jira.nuxeo.com/secure/ReleaseNote.jspa?projectId=10011&version=21422) is available in our bug tracking tool.
