---
"ft:title": "November 5, 2017"
"ft:originId": "nuxeo_studio_2017-11-05-studio-73_index"
---
<!-- source: studio\2017-11-05-studio-73\index.html -->

With this version, Studio Designer is now available as public beta. Studio Designer allows you to configure Nuxeo Server's Web UI more easily!

## Studio Designer Public Beta Availability

Studio Designer, our newest addition, is now entering a public beta phase.

If you wish to give it a try:

- Go to your project's application definition screen.

<img src="../images/dc6427d0-ae3d-44f9-8af2-5592ac2c48ed.png" alt="Application Definition" width="350">

- Add the Web UI dependency (available for Nuxeo Server LTS 2016 and above), then save.

<img src="../images/d7ed935f-6da2-41de-b849-8946870cc749.png" alt="Web UI Dependency" width="350">

You will then be able to switch between Studio Modeler and Studio Designer at anytime by using the buttons at the top right of your screen.

<img src="../images/b95da1e8-d20e-4d91-a573-cb2ab5d28e8a.png" alt="Studio button Modeler Designer" width="200">

Should you wish to become a Studio Designer expert, feel free to read the [Studio Designer documentation](https://docs.hyland.com/access?ft:originId=nuxeo_studio_working-in-view-designer_index) or [learn with video tutorials](https://university.hyland.com).

## Noticeable Bug Fixes

- When using the "title with link" widget, download icon now appears as expected ([NXS-4299](https://jira.nuxeo.com/browse/NXS-4299)).
- When using the document id in conjunction with the `IN` operator in a page provider, generated XML is now appropriate ([NXS-4289](https://jira.nuxeo.com/browse/NXS-4289)).

[More information about bugs fixed in this version](https://jira.nuxeo.com/issues/?jql=project %3D NXS AND fixVersion IN %28'72'%2C'73.0'%2C'73.0.1'%29) is available in our bugtracking tool.
