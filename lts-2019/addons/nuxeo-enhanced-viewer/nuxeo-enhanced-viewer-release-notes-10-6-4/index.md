---
"ft:title": "NEV 10.6.4"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-10-6-4_index"
---
<!-- source: nxdoc\1010\nuxeo-enhanced-viewer-release-notes-10-6-4\index.html -->

## What's new in NEV 10.6.4

### Summary

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>NEV Version</th>
<th>10.6.4</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>ARender version</strong></td>
<td>4.4.2.NX1.3</td>
</tr>
<tr>
<td><strong>Release date</strong></td>
<td>September 9th 2021</td>
</tr>
<tr>
<td><strong>Upgraded components</strong></td>
<td>ARender software, Previewer (ARender connector), Nuxeo addon (nuxeo-arender package)</td>
</tr>
</tbody>
</table>

### New Features

#### High Availability for the Previewer

The Previewer component is now scalable to guarantee service continuity and also support more user traffic by having several previewers for one application.

New properties have been introduced on ARender Previewer side in order to control the High-Availability deployment. A MongoDB backend is required to store sessions and OAuth 2 data.

You can find below the properties controlling this part:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Environment Key</th>
<th>ARENDERSRV_NUXEO_OAUTH2_STORAGE_BACKEND</th>
<th>ARENDERSRV_NUXEO_OAUTH2_STORAGE_MONGODB_SERVER</th>
<th>ARENDERSRV_NUXEO_OAUTH2_STORAGE_MONGODB_DBNAME</th>
<th>ARENDERSRV_NUXEO_OAUTH2_STORAGE_MONGODB_SSL</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Description</strong></td>
<td>Backend to use to store sessions and OAuth2 data. Possible values are local and mongodb</td>
<td>MongoDB server URL to use (mongodb://server:27017 for instance)</td>
<td>MongoDB database name to use for OAuth2 storage, default to arender</td>
<td>Use SSL for MongoDB connection, default to false</td>
</tr>
</tbody>
</table>

See [NEV-427](https://jira.nuxeo.com/browse/NEV-427), [NEV-261](https://jira.nuxeo.com/browse/NEV-261) and [NEV-449](https://jira.nuxeo.com/browse/NEV-449).

### Improvements

#### Allow Disabling Content Redaction and Watermark to Improve Performances

The Content Redaction (not supported on NEV by default) and the watermark features require time consuming operations that are not needed when not used. So, we added a configuration to disable those features and so increase overall performances, for customers not using both Content redaction and watermark features.

This can be done by adding the following environment variable:

```
ARENDERSRV_ARENDER_SERVER_DOCUMENT_RENDITIONS_ACTIVE=false
```

See [NEV-461](https://jira.nuxeo.com/browse/NEV-461).

#### Exclude Static Resources From Authentication

In order to save resources and so to improve performances, we excluded the static resources from the authentication path.

See [NEV-465](https://jira.nuxeo.com/browse/NEV-465).

### Major Fixes

#### Unexpected Rendered Document Eviction Causes Services Outage

We fixed a specific behavior occurring an eviction of the renderer version of the document although it was still needed. This behavior involved slowness and service crash.
