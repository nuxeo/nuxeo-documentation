---
"ft:title": "5.2.6"
"ft:originId": "nuxeo_client-apps_5.2.6-nuxeo-drive-release-notes_index"
---
<!-- source: client-apps\5.2.6-nuxeo-drive-release-notes\index.html -->

Welcome to the Release Notes for **Nuxeo Drive 5.2.6**

**Status**: **Release** <br> &#8594; [Changelog](https://github.com/nuxeo/nuxeo-drive/blob/master/docs/changes/5.2.6.md)

## General

### Fixes

#### [macOS] Fix windows maximization not being reversible

On macOS, the maximization of certain windows could not be undone and the user was stuck in fullscreen. The only way to get out of the situation was to use the activity monitor to force kill Drive. This issue has been partially fixed by making the user able to restore the window to it's normal size when pressing the `Escape` key.

&#8594; More on JIRA ticket [NXDRIVE-2730](https://jira.nuxeo.com/browse/NXDRIVE-2730).

## Direct Transfer

### Improvements

#### Fix Direct Transfer window stealing the foreground focus

In some case, the fact that the Direct Transfer file selection window is always on top can be problematic for some users. This behaviour has been changed and the window won't steal the foreground focus anymore.

&#8594; More on JIRA ticket [NXDRIVE-2732](https://jira.nuxeo.com/browse/NXDRIVE-2732).

## Download Links

- [GNU/Linux binary](https://community.nuxeo.com/static/drive-updates/release/nuxeo-drive-5.2.6-x86_64.AppImage)
- [macOS](https://community.nuxeo.com/static/drive-updates/release/nuxeo-drive-5.2.6.dmg)
- [Windows](https://community.nuxeo.com/static/drive-updates/release/nuxeo-drive-5.2.6.exe)
