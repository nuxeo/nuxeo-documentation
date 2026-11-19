---
"ft:title": "Version 3.0.10"
"ft:originId": "nuxeo_nxdoc_2021_web-ui-release-notes-3-0-10_index"
---
<!-- source: nxdoc\2021\web-ui-release-notes-3-0-10\index.html -->

!!! Tip
    **Release Notes:** This page mentions what's new. Refer to the [upgrade notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-upgrade-notes_index) to transition to this version.


## What's New in Web UI for LTS 2021 (version 3.0.10)

Introduces the ability to search and browse documents across multiple repositories.

### Noteworthy Changes

### Search Across Multiple Repositories

When configuring a page provider for LTS 2021 in Nuxeo Studio, you can activate the "multi repository" option to search and get results across your different repositories. Web UI will display them and let you navigate to them, no matter where they are located.

<img src="../images/d84cb333-d2d4-4500-b8fd-f6e14f34bec7.png" alt="multi-repo-page-provider.png" width="650">

![multi-repo-search-results.png](../images/bacbb4c8-e9b9-41d3-b37f-ad8045decca9.png)

If your search layout and result layout were already configured in LTS 2019, make sure to follow the [routing API upgrade notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-upgrade-notes-lts-2021_index) in order to get them working as expected.

### More Granular Coupling Between UI and Permissions

When configuring Web UI, it is important that some actions show as soon as you have the most granular permission to enable them. We made some changes in that regard for that release.

- The option to delete permanently documents is available when having the "Remove" permission instead of "Manage Everything".<br>[[WEBUI-580](https://jira.nuxeo.com/browse/WEBUI-580)]
- Permissions can be managed as soon as you have the "WriteSecurity" permission instead of "Manage Everything".<br>[[ELEMENTS-1451](https://jira.nuxeo.com/browse/ELEMENTS-1451)]

### Other

- Accessibility: when using a screen reader, the labels used to sort results are more explicit.<br>[[ELEMENTS-1427](https://jira.nuxeo.com/browse/ELEMENTS-1427)]
- Web UI is now compatible with strict CSP headers.<br>[[WEBUI-608](https://jira.nuxeo.com/browse/WEBUI-608)]
- The proper preview is displayed when navigating to another asset.<br>[[ELEMENTS-1453](https://jira.nuxeo.com/browse/ELEMENTS-1453)]
- The browser title is updated correctly when navigating.<br>[[WEBUI-245](https://jira.nuxeo.com/browse/WEBUI-245)]
- The Action bar is put to the background when opening the Creation popup.<br>[[WEBUI-620](https://jira.nuxeo.com/browse/WEBUI-620)]

## Learn More

[More information about released changes and fixed bugs](https://jira.nuxeo.com/issues/?jql=project IN %28'WEBUI', 'ELEMENTS'%29 AND fixVersion IN %28'3.0.10'%29 ORDER BY type DESC, priority DESC) is available in our bug tracking tool.
