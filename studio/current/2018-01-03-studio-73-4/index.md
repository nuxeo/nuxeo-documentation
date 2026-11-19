---
"ft:title": "January 3, 2018"
"ft:originId": "nuxeo_studio_2018-01-03-studio-73-4_index"
---
<!-- source: studio\2018-01-03-studio-73-4\index.html -->

Studio will now show your work in progress changes, commits to push or pull. It can be used to monitor your work status, and also to [review configuration changes](https://docs.hyland.com/access?ft:originId=nuxeo_studio_how-to-review-nuxeo-studio-configuration_index) made by others.

## Work Status Display

When looking at your current branch in the branch management screen, Studio will now display two zones.

### Work in Progress Zone

Displays anything that is not shared with your coworkers yet.

- Your work in progress with a blue indicator
- Commits you have not pushed yet with a green indicator

<img src="../images/8f29a0be-e53b-41ce-b772-c64858a20518.png" alt="WIP zone release notes" width="600">

### Merged Commits Zone

Displays all commits that are in the main branch.

- Commits with an orange indicator are not visible from you yet until you pull them.

!

<img src="../images/447cb17d-dad9-47a6-8e43-d4d85aa18603.png" alt="Merged Commits release-notes" width="600">

This new feature can also be used to execute a configuration review process: we wrote a [configuration review tutorial](https://docs.hyland.com/access?ft:originId=nuxeo_studio_how-to-review-nuxeo-studio-configuration_index) explaining this usage.

## Browser Support Information

Studio supports the latest Firefox and Google Chrome versions in the Modeler area. For Nuxeo Designer, only Google Chrome is currently supported. When using an unsupported browser, Studio will now show a warning message.

## Noticeable Bug Fixes

- The code editor in Studio Designer could not load in some situations. This is now fixed ([NXS-4450](https://jira.nuxeo.com/browse/NXS-4450)).
- It is now possible to use long commit messages in Nuxeo Studio ([NXS-4423](https://jira.nuxeo.com/browse/NXS-4423)).

[More information about bugs fixed in this version](https://jira.nuxeo.com/issues/?jql=project %3D NXS AND fixVersion IN %28'73.4'%29) is available in our bugtracking tool.
