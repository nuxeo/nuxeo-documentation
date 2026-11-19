---
"ft:title": "Nuxeo Enhanced Viewer Release Notes"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes_index"
---
<!-- source: nxdoc\1010\nuxeo-enhanced-viewer-release-notes\index.html -->

## What's new in NEV 2.3.0

!!! Caution
    **Breaking Change:** If you deploy NEV in a self-managed way, the following breaking change applies: Hazelcast was upgraded from 3.12.x to 4.x, which means that NEV prior to 2.3.x can not interact with NEV after 2.3.x. If you have deployed NEV in High Availability mode with Hazelcast, you can not do the rolling upgrade when updating to this version. The previous UI stack has to be shutdown before deploying the new version.


### Summary

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>NEV Version</th>
<th>2.3.0</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Upgraded components</strong></td>
<td>ARender Rendition, ARender Previewer (Nuxeo ARender connector)</td>
</tr>
<tr>
<td><strong>ARender Rendition version</strong></td>
<td>nuxeo-arender-document-service-broker 2.3.0, nuxeo-arender-document-renderer 2.3.0, nuxeo-arender-document-converter 2.3.0, nuxeo-arender-document-text-handler 2.3.0</td>
</tr>
<tr>
<td><strong>ARender Previewer (Nuxeo ARender connector) version</strong></td>
<td>nuxeo-arender-ui 2.3.0</td>
</tr>
</tbody>
</table>

### Improved Compatibility With Microsoft Office Files

This release introduces a new rendering engine that provides better compatibility when viewing complex Microsoft Office Word, Excel and Powerpoint files. <br>[[NEV-646](https://jira.nuxeo.com/browse/NEV-646)]

## Noteworthy Changes

- When using content redaction, downloading any file format with redactions returns a redacted PDF file instead of showing an error.<br>[[NEV-627](https://jira.nuxeo.com/browse/NEV-627)]

## Learn More

[More information about released changes and fixed bugs](https://jira.nuxeo.com/issues/?jql=project IN %28'NEV'%29 AND fixVersion IN %28'arender-2.3.0'%29 ORDER BY type DESC, priority DESC) is available in our bug tracking tool.

## NEV Release Notes Summary

<!--
| [NEV 2.3.0](/nxdoc/1010/nuxeo-enhanced-viewer-release-notes-2-3-0/)   | Improves compatibility when viewing microsoft office files            |
-->

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Version</th>
<th>Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-2-2-1_index">NEV 2.2.1</a></td>
<td>Security and bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-2-2-0_index">NEV 2.2.0</a></td>
<td>Introduces content redaction</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-2-1-4_index">NEV 2.1.4</a></td>
<td>Security update</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-2-1-3_index">NEV 2.1.3</a></td>
<td>Authenticate to NEV only, from a third-party system</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-2-1-2_index">NEV 2.1.2</a></td>
<td>Bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-2-1-0_index">NEV 2.1.0</a></td>
<td>Major observability improvements and bugfixes.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-2-0-0_index">NEV 2.0.0</a></td>
<td>Major version with new features, UI improvements, architectural changes, bug fixes, and improvements.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeo-enhanced-viewer-release-notes-10-6-11_index">NEV 10.6.11</a></td>
<td>Download with FDF annotations support</td>
</tr>
</tbody>
</table>
