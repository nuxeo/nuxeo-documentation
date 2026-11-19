---
"ft:title": "5.3.0"
"ft:originId": "nuxeo_client-apps_5.3.0-nuxeo-drive-release-notes_index"
---
<!-- source: client-apps\5.3.0-nuxeo-drive-release-notes\index.html -->

Welcome to the Release Notes for **Nuxeo Drive 5.3.0**

**Status**: **Release** <br> &#8594; [Changelog](https://github.com/nuxeo/nuxeo-drive/blob/master/docs/changes/5.3.0.md)

## General

### New feature: Document Type Selection

A new feature **Document type selection** has been added to the **Features** tab that can be enabled or disabled. This feature is adding 2 new fields on the direct transfer screen to let you choose the type of folder(s) and/or file(s) you are about to transfer as Web UI is doing. These fields are updating depending on your access rights and the remote path you are navigating in.

!!! Caution
    Once this feature enabled, if you want to downgrade to a previous version of Nuxeo Drive, make sure to remove the feature `feature_document_type_selection` from your `config.ini` file.


&#8594; More on JIRA ticket [NXDRIVE-1999](https://jira.nuxeo.com/browse/NXDRIVE-1999).

### Support of Self-Signed Certificates

An issue was preventing the support of self-signed certificates when adding new account, it's now fixed.

&#8594; More on JIRA ticket [NXDRIVE-2779](https://jira.nuxeo.com/browse/NXDRIVE-2779).

## Download Links

- [GNU/Linux binary](https://community.nuxeo.com/static/drive-updates/release/nuxeo-drive-5.3.0-x86_64.AppImage)
- [macOS](https://community.nuxeo.com/static/drive-updates/release/nuxeo-drive-5.3.0.dmg)
- [Windows](https://community.nuxeo.com/static/drive-updates/release/nuxeo-drive-5.3.0.exe)
