---
"ft:title": "NEV 10.6.3"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-10-6-3_index"
---
<!-- source: nxdoc\1010\nuxeo-enhanced-viewer-release-notes-10-6-3\index.html -->

## What's new in NEV 10.6.3

### Summary

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>NEV Version</th>
<th>10.6.3</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>ARender version</strong></td>
<td>4.4.2.NX1.1</td>
</tr>
<tr>
<td><strong>Release date</strong></td>
<td>June 22nd 2021</td>
</tr>
<tr>
<td><strong>Upgraded components</strong></td>
<td>Previewer (ARender connector)</td>
</tr>
</tbody>
</table>

### Improvements

#### Increase the Number of Tomcat Threads on Previewer

In order to support more traffic and to serve more requests, we have increased the maximum number of Tomcat threads on the Previewer.

The default setting is now set to 800 (compared to 200 previously).

See [NEV-451](https://jira.nuxeo.com/browse/NEV-451).
