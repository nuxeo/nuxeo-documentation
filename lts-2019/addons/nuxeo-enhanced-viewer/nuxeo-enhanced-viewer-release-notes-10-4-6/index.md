---
"ft:title": "NEV 10.4.6"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-10-4-6_index"
---
<!-- source: nxdoc\1010\nuxeo-enhanced-viewer-release-notes-10-4-6\index.html -->

## What's new in NEV 10.4.6

### Summary

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>NEV Version</th>
<th>10.4.6</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>ARender version</strong></td>
<td>4.2.0.NX1.7</td>
</tr>
<tr>
<td><strong>Release date</strong></td>
<td>April 2nd 2021</td>
</tr>
<tr>
<td><strong>Upgraded components</strong></td>
<td>ARender software, Previewer (ARender connector), Nuxeo addon (nuxeo-arender package)</td>
</tr>
</tbody>
</table>

This new version is dedicated to bug fixing.

### Major Fixes

#### Thread Deadlock on the Document File Storage Service

Additional Deadlocks have been fixed following the initial fix [NEV-399](https://jira.nuxeo.com/browse/NEV-399)

See [NEV-418](https://jira.nuxeo.com/browse/NEV-418).

#### Fix the DFS oldStyleJPG Error

Clean logs by removing irrelevant exception error in the logs of the Document File Storage service.

See [NEV-404](https://jira.nuxeo.com/browse/NEV-404).

#### Fix group permission on files copied to previewer image

Since the NEV 10.3.x release, the files copied inside the docker image don't have the group write permissions which is an issue when mounting additional configuration inside `/docker-entrypoint-init.d` because the entrypoint can't append to destination file.

See [NEV-345](https://jira.nuxeo.com/browse/NEV-345).
