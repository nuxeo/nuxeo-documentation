---
"ft:title": "Nuxeo Dev Tools Extension"
"prodname": "Nuxeo"
"component": "Tools for the Nuxeo Platform"
"vrm_release": "LTS 2016"
"ft:locale": "en-US"
"ArchiveStatus": "Archived"
"ft:originId": "nuxeo_nxdoc_810_nuxeo-dev-tools-extension_index"
---
<!-- source: nxdoc\810\nuxeo-dev-tools-extension\index.html -->

The Nuxeo Dev Tools browser extension places some of the more commonly performed actions in the Nuxeo Platform at the administrator's fingertips in a popup window in Google Chrome or Mozilla Firefox.

<img src="images/nuxeo-dev-tools-extension.png" alt="Nuxeo Dev Tools extension" width="600">

## Installation

### Requirements

The Nuxeo Dev Tools extension requires Nuxeo Platform 8.2 and above.

### Installation from the Stores

You can install it directly from the [Chrome Web Store](https://chrome.google.com/webstore/detail/nuxeo-extension/kncphbjdicjganncpalklkllihdidcmh) or [Mozilla Add-ons](https://addons.mozilla.org/en-US/firefox/addon/nuxeo-dev-tools/).

### Building from GitHub

Alternatively you can build from our GitHub repository:

```
$ git clone [email protected]:nuxeo/nuxeo-browser-extension.git
$ cd nuxeo-browser-extension
$ npm install && bower install
$ gulp build:<browser>
```

## Features

Features include:

- Hot Reload on related Studio project
- Link to Studio project
- Link to Automation Documentation
- Restart server
- Rebuild Elasticsearch Index
- Connect to API Playground
- Toggle Automation Call Tracing
- Useful Links menu
- Document Search with JSON export (search with path, GUID or file name)

    <img src="images/nuxeo-dev-tools-extension-search.png" alt="Searching documents from the Nuxeo Dev Tools extension" width="600">

    <br><br>

- One-click JSON export of document in current active tab

    <img src="images/nuxeo-dev-tools-extension-json-export.png" alt="JSON Export of a document using the Nuxeo Dev Tools extension" width="600">


## Limitations

- Multiple Nuxeo projects are not supported.
- The extension is only active when a Nuxeo instance in the current active tab.
- The Hot Reload and Go To Studio buttons are only active when a Studio project is associated with the current Nuxeo server.
- [CORS config](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_cross-origin-resource-sharing-cors_index) must be activated in your Nuxeo server to connect to your repository on API Playground.
