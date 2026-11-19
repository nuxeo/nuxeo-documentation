---
"ft:title": "April 17, 2018"
"ft:originId": "nuxeo_studio_2018-04-17-studio-73-11-1_index"
---
<!-- source: studio\2018-04-17-studio-73-11-1\index.html -->

This release makes it easier to create a document type when using Web UI.

## Easier Document Type Creation Process

When configuring a document type, the **SVG icon** option is now available if your application has a dependency to the **Web UI** addon.

<img src="../images/debeeb49-3425-479a-9cf6-ddc78852a037.png" alt="SVG Icon" width="450">

From there, you can select any SVG file available in the Studio project resources or upload your own. This file will automatically be used in Web UI's document creation popup dialog.

If you have already configured your document type icons by uploading the corresponding files in Designer's **Resources** tab, they can be kept and will override the configuration made in the **SVG icon** field.

## Noteworthy Improvements and Bugfixes

- When using Web UI, the Resolution Actions tab is now available to configure your workflow tasks buttons ([NXS-4689](https://jira.nuxeo.com/browse/NXS-4689)).
- Tabs in automation scripting are now consistent (converted to 2 spaces in both manually written and auto-formatted scripts) ([NXS-4691](https://jira.nuxeo.com/browse/NXS-4691)).

[More information about bugs fixed in this version](https://jira.nuxeo.com/issues/?jql=project %3D NXS AND fixVersion IN %28'73.11','73.11.1'%29) is available in our bugtracking tool.
