---
"ft:title": "Version 3.0.41"
"ft:originId": "nuxeo_nxdoc_2021_web-ui-release-notes-3-0-41_index"
---
<!-- source: nxdoc\2021\web-ui-release-notes-3-0-41\index.html -->

!!! Tip
    **Release Notes:** This page mentions what's new. Refer to the [upgrade notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-upgrade-notes_index) to transition to this version.


## What’s New in Web UI for LTS 2021 (Version 3.0.41)

- Improved RTL support in Quill editor for proper text alignment, list formatting, and overall direction handling.

### Other Noteworthy Changes

- Fixed an issue where the restore operation incorrectly used the current document's ID instead of the previous version's ID. Now, the correct previous version ID is passed, and the document is restored without unnecessary checkout.<br>
- Resolved an issue where the arrow key navigation caused two documents to be highlighted simultaneously. Now, only the currently selected document is highlighted correctly.<br>
- Fixed issue for date picker where dates were not getting applied on first click.<br>
- Fixed error in saved searches when the author was deleted.<br>
- The contrast of data table headers has been improved to comply with AA accessibility standards, ensuring better readability and visibility.<br>
