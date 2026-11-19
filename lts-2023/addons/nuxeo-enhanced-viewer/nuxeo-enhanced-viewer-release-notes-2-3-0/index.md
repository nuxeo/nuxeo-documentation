---
"ft:title": "NEV 2.3.0"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-enhanced-viewer-release-notes-2-3-0_index"
---
<!-- source: nxdoc\2023\nuxeo-enhanced-viewer-release-notes-2-3-0\index.html -->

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
