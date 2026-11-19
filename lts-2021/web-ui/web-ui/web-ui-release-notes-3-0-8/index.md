---
"ft:title": "Version 3.0.8"
"ft:originId": "nuxeo_nxdoc_2021_web-ui-release-notes-3-0-8_index"
---
<!-- source: nxdoc\2021\web-ui-release-notes-3-0-8\index.html -->

!!! Tip
    **Release Notes:** This page mentions what's new. Refer to the [upgrade notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-upgrade-notes_index) to transition to this version.


## What's New in Web UI for LTS 2021 (version 3.0.8)

This is a bugfix release.

### Noteworthy Changes

### Accessibility

- Links to download picture renditions are now mentioned when using a screen reader.<br>[[WEBUI-353](https://jira.nuxeo.com/browse/WEBUI-353)]
- Links in the selection toolbar can be detected when using a screen reader.<br>[[WEBUI-558](https://jira.nuxeo.com/browse/WEBUI-558)]

### Other

- Fixed a regression introduced in version `3.0.7` where selection in a `nuxeo-data-table` element would not work anymore.<br>[[ELEMENTS-1423](https://jira.nuxeo.com/browse/ELEMENTS-1423)]
- Column headers and the data below are correctly aligned.<br>[[ELEMENTS-1430](https://jira.nuxeo.com/browse/ELEMENTS-1430)]
- The Clear button in the search form triggers and updates the results.<br>[[ELEMENTS-1416](https://jira.nuxeo.com/browse/ELEMENTS-1416)]

## Learn More

[More information about released changes and fixed bugs](https://jira.nuxeo.com/issues/?jql=project IN %28'WEBUI', 'ELEMENTS'%29 AND fixVersion IN %28'3.0.8'%29 ORDER BY type DESC, priority DESC) is available in our bug tracking tool.
