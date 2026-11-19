---
"ft:title": "Version 3.1.24"
"ft:originId": "nuxeo_nxdoc_2023_web-ui-release-notes-3-1-24_index"
---
<!-- source: nxdoc\2023\web-ui-release-notes-3-1-24\index.html -->

!!! Tip
    **Release Notes:** This page mentions what's new. Refer to the [upgrade notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_web-ui-upgrade-notes_index) to transition to this version.


## What’s New in Web UI for LTS 2023 (Version 3.1.24)

**Enhancements**

- ***Saved Searches dropdown list is filterable*** Users can type in the search box to quickly narrow down the list and find the desired entry more efficiently.

**Security Improvements**

- ***Resolved GitHub Code Scan Alert*** Fixed incomplete string escaping and improved input validation to enhance security and prevent injection risks.
- ***Updated Maven Repository URLs to HTTPS*** All Maven repository URLs now use HTTPS instead of HTTP, securing artifact downloads/uploads and mitigating potential MITM (Man-in-the-Middle) attacks.

**Bug Fixes & Upgrades**

- ***Crowdin Version Upgrade*** Updated Crowdin to v2.12.0 to resolve translation synchronization issues.
- ***Datepicker Widget Translations*** Fixed missing translations for the newly introduced Datepicker widget, including “Today” and “Cancel” buttons. Future improvements for date format placeholders are planned.
- ***Readonly Date Picker Behavior*** Corrected the readonly nuxeo-date-picker so its value cannot be changed and removed the clear (cross) icon for better UX consistency.

<br>
