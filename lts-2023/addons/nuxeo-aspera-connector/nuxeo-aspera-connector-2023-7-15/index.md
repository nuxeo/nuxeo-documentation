---
"ft:title": "Nuxeo Aspera 2023.7.15"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-aspera-connector-2023-7-15_index"
---
<!-- source: nxdoc\2023\nuxeo-aspera-connector-2023-7-15\index.html -->

## What's New in Aspera for LTS 2023 (version 2023.7.15)

This is a bugfix and improvement release.

## Released Changes

### Opt Out of Updated Event in AsperaCompleteWork

Uploading assets via Aspera previously triggered both a "documentCreated" and a "documentUpdated" event, which resulted in duplicate notifications. This has been corrected so that only a single event is generated per asset upload, ensuring only one notification is sent, consistent with standard Nuxeo upload behavior. <br>

### Initiate Aspera Download in One API Call

Previously, initiating an Aspera download required a call to GetChildrenBlobs and the results were passed to another endpoint for further processing. This process has been simplified where a client can now initiate a download directly with a single API call through a new endpoint. <br>

### Fix Aspera Connector Functional Tests

Aspera connector functional tests were failing due to Node.js version incompatibilities. The tests have been fixed by upgrading and aligning with Node.js 22. <br>
