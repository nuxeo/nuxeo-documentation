---
"ft:title": "August 8, 2017"
"ft:originId": "nuxeo_studio_2017-08-08-studio-66_index"
---
<!-- source: studio\2017-08-08-studio-66\index.html -->

This release brings the ability to enable or disable any feature created in Nuxeo Studio on the fly, and bug fixes.

## New Features

### Ability to Disable Features Temporarily

Nuxeo Studio now allows you to disable any feature temporarily. Just toggle the switch on the top right side of the feature's screen, and you can enable or disable it on demand.

<img src="../images/06bb01c9-ac9a-42de-a002-17d2c19cf7d7.png" alt="Enabled Feature" width="500">

This change is meant to prevent you from having to deploy something meant for a testing environment, pinpointing where a specific behavior comes from, or to help you while refactoring your project.

When a feature is disabled, Nuxeo Studio will behave as if it doesn't exist, and the corresponding configuration won't be generated.

<img src="../images/b134d28e-919f-4e9b-bd69-903aa8bfe35d.png" alt="Disabled Feature" width="500">

When disabled the feature name appears as striked in the list so that you can tell which features are currently disabled at a glimpse.

<img src="../images/9fc7a192-0bad-4f88-a4cf-affff6694e49.png" alt="Disabled Feature List" width="350">

## Bug Fixes

- In page providers and content views, the `=` operator is now available for simple multivalued properties.
- In automation scripting, the `ctx.currentUser` and `ctx.currentDate` are not suggested anymore as they are not always available. We recommend using `currentUser` and `currentDate` instead.
- The `VideoSlice` operation now uses `true` by default for the `encode` parameter to reflect the default value in Nuxeo Server.
- Generic suggestion widgets now provide an operation id when none is specified in their configuration.

[More details on bugs fixed in this version](https://jira.nuxeo.com/issues/?jql=fixVersion%20%3D%20%2266%22%20AND%20project%20%3D%20NXS) are available in our bugtracking tool.
