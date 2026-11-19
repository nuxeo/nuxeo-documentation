---
"ft:title": "NEV 10.6.11"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-10-6-11_index"
---
<!-- source: nxdoc\1010\nuxeo-enhanced-viewer-release-notes-10-6-11\index.html -->

## What's new in NEV 10.6.11

### Summary

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>NEV Version</th>
<th>10.6.11</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>ARender version</strong></td>
<td>4.4.2.NX1.8</td>
</tr>
<tr>
<td><strong>Release date</strong></td>
<td>December 17th 2021</td>
</tr>
<tr>
<td><strong>Upgraded components</strong></td>
<td>ARender software, Previewer (ARender connector)</td>
</tr>
</tbody>
</table>

This new version is dedicated to the Log4j vulnerabilities (CVE-2021-45046) remediation.

### Major Fixes

#### Log4j Vulnerabilities

Following the [Log4j vulnerabilities (CVE-2021-45046)](https://logging.apache.org/log4j/2.x/security.html), we have removed unsafe log4j dependencies on the rendition services.

See [NEV-514](https://jira.nuxeo.com/browse/NEV-514).
