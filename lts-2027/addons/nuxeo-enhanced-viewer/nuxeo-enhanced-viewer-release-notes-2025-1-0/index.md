---
"ft:title": "NEV 2025.1.0"
"ft:originId": "nuxeo_nxdoc_nuxeo-enhanced-viewer-release-notes-2025-1-0_index"
---
<!-- source: nxdoc\nuxeo-enhanced-viewer-release-notes-2025-1-0\index.html -->

## What's new in NEV 2025.1.0

### Summary

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>NEV Version</th>
<th>2025.1.0</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Included ARender Version</strong></td>
<td>2023.10.1</td>
</tr>
</tbody>
</table>

### Content Redaction Feature Can Now Be Disabled by Configuration

It is now possible to completely disable Content Redaction on Nuxeo Enhanced Viewer by putting this environment variable on the `nuxeo/arender-ui` Docker image:

```
ARENDERSRV_NUXEO_ARENDER_CONTENT_REDACTION_ENABLED=false
```

If you’re using the NEV Helm Chart, you can set it to your values:

```
arender:
  viewer:
    environment:
      ARENDERSRV_NUXEO_ARENDER_CONTENT_REDACTION_ENABLED: "false"
```

### ARender Software Was Updated to 2023.10.1

ARender was updated to the latest version, see the various Release Notes:

- [ARender 2023.9.0 Release Notes](https://hub.arender.io/technical-blog/release-note/2025/release-note-2023-9-0)
- [ARender 2023.10.0 Release Notes](https://hub.arender.io/technical-blog/release-note/2025/release-note-2023-10-0)
