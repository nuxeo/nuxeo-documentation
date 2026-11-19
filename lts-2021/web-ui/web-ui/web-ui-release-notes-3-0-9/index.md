---
"ft:title": "Version 3.0.9"
"ft:originId": "nuxeo_nxdoc_2021_web-ui-release-notes-3-0-9_index"
---
<!-- source: nxdoc\2021\web-ui-release-notes-3-0-9\index.html -->

!!! Tip
    **Release Notes:** This page mentions what's new. Refer to the [upgrade notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-upgrade-notes_index) to transition to this version.


## What's New in Web UI for LTS 2021 (version 3.0.9)

Introduces the ability to bulk edit documents through the UI.

### Noteworthy Changes

### Bulk Edit Documents

As a follow up to our focus on [bulk actions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-bulk-actions_index), this release introduces the ability to bulk edit large sets of documents. See [how to create your custom bulk edit forms using Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-create-bulk-edit-form-studio_index) for a complete tutorial.

### Other

- The number of documents impacted by a bulk action is hidden until the information becomes available.<br>[[ELEMENTS-1449](https://jira.nuxeo.com/browse/ELEMENTS-1449)]
- The actual number of documents selected is shown when selecting over 10k.<br>[[WEBUI-622](https://jira.nuxeo.com/browse/WEBUI-622)]
- An error is displayed when a newly created user already exists.<br>[[ELEMENTS-1426](https://jira.nuxeo.com/browse/ELEMENTS-1426)]
- The message "No results" is shown only when no more data is loading.<br>[[ELEMENTS-1434](https://jira.nuxeo.com/browse/ELEMENTS-1434)]
- The nuxeo-directory-radio-group widget shows selected values at document creation.<br>[[ELEMENTS-1440](https://jira.nuxeo.com/browse/ELEMENTS-1440)]
- Audit data is correctly shown when scrolling over the 40 first entries.<br>[[WEBUI-615](https://jira.nuxeo.com/browse/WEBUI-615)]
- Rendition download icons take into account the theme variables.<br>[[WEBUI-524](https://jira.nuxeo.com/browse/WEBUI-524)]
- Required inputs works within layout blocks.<br>[[ELEMENTS-1439](https://jira.nuxeo.com/browse/ELEMENTS-1439)]

## Learn More

[More information about released changes and fixed bugs](https://jira.nuxeo.com/issues/?jql=project IN %28'WEBUI', 'ELEMENTS'%29 AND fixVersion IN %28'3.0.9'%29 ORDER BY type DESC, priority DESC) is available in our bug tracking tool.
