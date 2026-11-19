---
"ft:title": "5.2.8"
"ft:originId": "nuxeo_client-apps_5.2.8-nuxeo-drive-release-notes_index"
---
<!-- source: client-apps\5.2.8-nuxeo-drive-release-notes\index.html -->

Welcome to the Release Notes for **Nuxeo Drive 5.2.8**

**Status**: **Release** <br> &#8594; [Changelog](https://github.com/nuxeo/nuxeo-drive/blob/master/docs/changes/5.2.8.md)

## Direct Transfer

### Fix

#### Direct Transfer Popup Behavior

On Direct Transfer screen, when the popup is in full-screen mode you can now minimize it by pressing the Esc button on your keyboard.

&#8594; More on JIRA ticket [NXDRIVE-2737](https://jira.nuxeo.com/browse/NXDRIVE-2737).

## Synchronization

### Fix

#### Synchronize Folders with Special Characters

A bug was found on Windows when synchronizing folder with dot at the end of the filename, it was considered as an incorrect file extension. Nuxeo Drive now sanitizes the value (name or title) used to create a folder during the synchronization.

&#8594; More on JIRA ticket [NXDRIVE-2751](https://jira.nuxeo.com/browse/NXDRIVE-2751).

## Download Links

- [GNU/Linux binary](https://community.nuxeo.com/static/drive-updates/release/nuxeo-drive-5.2.8-x86_64.AppImage)
- [macOS](https://community.nuxeo.com/static/drive-updates/release/nuxeo-drive-5.2.8.dmg)
- [Windows](https://community.nuxeo.com/static/drive-updates/release/nuxeo-drive-5.2.8.exe)
