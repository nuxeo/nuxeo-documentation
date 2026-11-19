---
"ft:title": "NEV 10.4.3"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-10-4-3_index"
---
<!-- source: nxdoc\1010\nuxeo-enhanced-viewer-release-notes-10-4-3\index.html -->

## What's new in NEV 10.4.3

### Summary

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>NEV Version</th>
<th>10.4.3</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>ARender version</strong></td>
<td>4.2.0.NX1.3</td>
</tr>
<tr>
<td><strong>Release date</strong></td>
<td>February 11th 2021</td>
</tr>
<tr>
<td><strong>Upgraded components</strong></td>
<td>ARender software, Previewer (ARender connector), Nuxeo addon (nuxeo-arender package)</td>
</tr>
</tbody>
</table>

This new version is dedicated to bug fixing.

### Major Fixes

#### ARender Broker and Renderer stability improvement

ARender Broker and Renderer services were crashing and restart at the same time due to healthcheck probes instability.

See [NEV-381](https://jira.nuxeo.com/browse/NEV-381).
