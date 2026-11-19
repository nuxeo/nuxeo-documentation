---
"ft:title": "NEV 10.5"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-10-5_index"
---
<!-- source: nxdoc\1010\nuxeo-enhanced-viewer-release-notes-10-5\index.html -->

## What's new in NEV 10.5

### Summary

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>NEV version</th>
<th>10.5</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>ARender version</strong></td>
<td>4.2.0.NX2.0</td>
</tr>
<tr>
<td><strong>Release date</strong></td>
<td>April 20th 2021</td>
</tr>
<tr>
<td><strong>Upgraded components</strong></td>
<td>ARender software, Previewer (ARender connector), Nuxeo addon (nuxeo-arender package)</td>
</tr>
</tbody>
</table>

### Improvements

#### Make the Rendition Service "Document File Storage" HA

The rendition service "Document File Storage" is now HA (High Availability) to support a high level of charge and prevent service degradation in case of an instance crash.

See [NEV-425](https://jira.nuxeo.com/browse/NEV-425).

### Major Fixes

#### Infinite Loop When Opening TIFF Files

An infinite loop occurred when opening some TIFF files on the rendition service, producing slowness in the preview of the files.

See [NEV-429](https://jira.nuxeo.com/browse/NEV-429).
