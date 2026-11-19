---
"ft:title": "7.0.0"
"ft:originId": "nuxeo_client-apps_7.0.0-nuxeo-drive-release-notes_index"
---
<!-- source: client-apps\7.0.0-nuxeo-drive-release-notes\index.html -->

Welcome to the Release Notes for **Nuxeo Drive 7.0.0**

**Status**: **Release** <br> &#8594; [Changelog](https://github.com/nuxeo/nuxeo-drive/blob/master/docs/changes/7.0.0.md)

## New Features

### New direct download feature

You can now download large files directly. With new backend services and an updated interface, large file downloads are now easier, and more reliable.

## Improvements

### Updated platforms and runtimes

Updated the app to use PyQt6 and Node.js 24 so that it matches modern platforms and tools. The app now works better with current systems and is easier to maintain and improve over time.

## Security Vulnerability Fixes

### Safer dependencies and libraries

We fixed security issues in several core libraries, including Authlib, pip, Pygments, cryptography, Requests, and the way pytest handles temporary folders. These changes make the app more secure.

## Fixes

### Stability and user experience

Fixed Windows app startup issues and improved the Microsoft Windows installer so that the existing Drive instance is stopped before installing. Also, resolved a Direct Transfer Web UI icon problem that occurred when target names contained spaces.

## Download Links

- [GNU/Linux binary](https://community.nuxeo.com/static/drive-updates/release/nuxeo-drive-7.0.1-x86_64.AppImage)
- [macOS](https://community.nuxeo.com/static/drive-updates/release/nuxeo-drive-7.0.1.dmg)
- [Windows](https://community.nuxeo.com/static/drive-updates/release/nuxeo-drive-7.0.1.exe)
