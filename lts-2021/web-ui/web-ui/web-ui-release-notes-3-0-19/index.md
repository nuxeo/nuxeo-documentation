---
"ft:title": "Version 3.0.19"
"ft:originId": "nuxeo_nxdoc_2021_web-ui-release-notes-3-0-19_index"
---
<!-- source: nxdoc\2021\web-ui-release-notes-3-0-19\index.html -->

!!! Tip
    **Release Notes:** This page mentions what's new. Refer to the [upgrade notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-upgrade-notes_index) to transition to this version.


## What’s New in Web UI for LTS 2021 (Version 3.0.19)

This release helps differentiating views from downloads in the activity and audit.

### Differentiate Views from Downloads (General Availability)

The audit and activity better reflect actions done in Web UI. This feature is now generally available and works with all supported file types.

When visiting a document, the activity tab shows this action as a view. Activities are registered as a download only when clicking on a download button.

![view-vs-download-activity.png](../images/ce1d325b-1e37-4351-ac5c-3f04990ee0ad.png)

In the history tab and in the audit, views are distinguished by a specific comment. The action performed is still shown as a download because a download technically happens at the server level.

![view-vs-download-history.png](../images/2bfc18e1-8869-4ac3-b177-b681c280ac9b.png)

!!! Tip
    **Beta feature:** This feature is in beta state and works on a limited scope at this stage. Images and videos are supported (independently from the document type being used). Support for other file types will come in a future update.


### Other Noteworthy Changes

- Search aggregates are updated after applying a new filter.<br>[[ELEMENTS-1575](https://jira.nuxeo.com/browse/ELEMENTS-1575)]
- Spreadsheet editor handles Document fields.<br>[[WEBUI-1031](https://jira.nuxeo.com/browse/WEBUI-1031)]
- The blob update does not trigger a download any more.<br>[[ELEMENTS-1534](https://jira.nuxeo.com/browse/ELEMENTS-1534)]
- The popup disappears when pushing the Cancel button, even with special configurations.<br>[[WEBUI-1030](https://jira.nuxeo.com/browse/WEBUI-1030)]
- nuxeo-directory-suggestion for a boolean value works with saved searches.<br>[[ELEMENTS-1568](https://jira.nuxeo.com/browse/ELEMENTS-1568)]

## Learn More

[More information about released changes and fixed bugs](https://jira.nuxeo.com/issues/?jql=project IN %28%27WEBUI%27%2C %27ELEMENTS%27%29 AND fixVersion IN %28%273.0.19%27%29 ORDER BY 'Epic Link' ASC%2C type DESC%2C 'Backlog priority' DESC%2C component DESC%2C priority DESC) is available in our bug tracking tool.
