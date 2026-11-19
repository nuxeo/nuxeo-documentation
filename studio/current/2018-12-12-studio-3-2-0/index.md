---
"ft:title": "December 12, 2018"
"ft:originId": "nuxeo_studio_2018-12-12-studio-3-2-0_index"
---
<!-- source: studio\2018-12-12-studio-3-2-0\index.html -->

<!--
Faster layouts configuration.
-->

## Faster Layouts Configuration

All layouts for a given document type or all tasks layouts for a given workflow can be generated at once. Simply press the `Configure Missing Layouts` button from the document type or workflow overview in Studio Designer. As the name suggests, no data is overwritten by using it: it is there to help you bootstrap a default configuration faster.

![Configure Missing Layouts](../images/configure-missing-layouts.png)

## Noteworthy Improvements and Bugfixes

- Studio Designer takes into account editable variables in workflows ([NXS-4912](https://jira.nuxeo.com/browse/NXS-4912)).
- Studio Designer does not warn about an invalid chrome version ([NXS-5052](https://jira.nuxeo.com/browse/NXS-5052)).
- Schemas appear only once when configuring default document type layouts ([NXS-4890](https://jira.nuxeo.com/browse/NXS-4890)).
- Editing columns for multivalued complex fields generates valid HTML ([NXS-4974](https://jira.nuxeo.com/browse/NXS-4974)).

[More information about bugs fixed since last release notes](https://jira.nuxeo.com/issues/?jql=project %3D NXS AND fixVersion IN %28'3.2.0','3.2.1'%29) is available in our bug tracking tool.
