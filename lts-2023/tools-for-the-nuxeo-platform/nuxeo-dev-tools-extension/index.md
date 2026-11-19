---
"ft:title": "Nuxeo Dev Tools Extension"
"prodname": "Nuxeo"
"component": "Tools for the Nuxeo Platform"
"vrm_release": "LTS 2023"
"ft:locale": "en-US"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-dev-tools-extension_index"
---
<!-- source: nxdoc\2023\nuxeo-dev-tools-extension\index.html -->

The Nuxeo Dev Tools browser extension puts some of the more commonly performed actions in the Nuxeo Platform at the administrator's fingertips in a popup window in Google Chrome or Mozilla Firefox.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-dev-tools-extension/nuxeo-dev-tools-extension.png" alt="Nuxeo Dev Tools extension" width="600"> -->

!!! Tip
    Watch the related courses on Hyland University

    - [Video on the Nuxeo Browser Extension](https://university.hyland.com/courses/e4037)


## Installation

### Requirements

- The **Nuxeo Dev Tools** extension requires Nuxeo Platform 8.2 and above.
- If using an **LTS distribution**, all available hotfixes should be installed.

### Installation

You can install directly from the [Chrome Web Store](https://chrome.google.com/webstore/detail/nuxeo-extension/kncphbjdicjganncpalklkllihdidcmh) or [Mozilla Addons](https://addons.mozilla.org/en-US/firefox/addon/nuxeo-dev-tools/).

### Building from GitHub

Alternatively you can build from our [GitHub repository](https://github.com/nuxeo/nuxeo-browser-extension):

```
$ git clone [email protected]:nuxeo/nuxeo-browser-extension.git
$ cd nuxeo-browser-extension
$ npm install
$ gulp clean build
```

## Features

Features include:

- **Hot Reload** of your registered Nuxeo Studio project
- **Designer Live Preview** of Web UI customizations
- **Restart** server
- Rebuild **Elasticsearch** Index
- Connect to **API Playground**
- **Automation Call Tracing** toggle
- **Useful Links** menu
- **Document Search** with JSON export (search with path, GUID or file name)

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-dev-tools-extension/nuxeo-dev-tools-extension-search.png" alt="Searching documents from the Nuxeo Dev Tools extension" width="600"> -->

- One-click **JSON export** of document in current active tab

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-dev-tools-extension/nuxeo-dev-tools-extension-json-export.png" alt="JSON Export of a document using the Nuxeo Dev Tools extension" width="600"> -->

- **Chrome Omnibox** to search for documents without even opening the extension
- Link to our **Customer Feedback Portal** from the **About** page. You can vote for requested features or even suggest your own, anonymously if you wish.

### Hot Reload

Hot reloading updates your instance with all your Nuxeo Studio customizations.

1. Install the extension (see Installation or Building from GitHub).
2. Make sure **Dev mode** is enabled by checking your `nuxeo.conf` file (`org.nuxeo.dev=true` should be enabled).
3. Start your Nuxeo instance.<br>
4. Modify your Studio Project.
5. Go to your running server.
6. In the extension bar, open the Nuxeo Dev Tools extension.
7. In the pop-up window, click on **Hot Reload**. When the browser refreshes, the instance will be updated with your modifications.

### Designer Live Preview

Preview your Web UI customizations without having to wait for a hot reload.

1. Open your browser and navigate to your Nuxeo instance.
2. In a separate tab, log into Studio.
3. From the browser extension, activate the **Designer Live Preview** toggle.
4. Customize the Web UI from Studio Designer and save your changes.
5. Refresh your browser and see your customizations in the Web UI!

### Chrome Omnibox

- In the Chrome URL field, enter `nx` then hit tab. This will activate the **Nuxeo Dev Tools** omnibox.
- Enter the **correct path** or **GUID** of an existing document and the document JSON will open in a separate tab.
- Entering plain text will perform a **full-text search**, or you can enter an **NXQL query**.
- Searches return the first 5 results in a dropdown window from the omnibox.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-dev-tools-extension/omnibox.gif" alt="Chrome Omnibox search" width="600"> -->


## Limitations

- Multiple Studio projects are not supported.
- The extension is only active when a Nuxeo instance is in the current active tab.
- The **Hot Reload** and **Designer Live Preview** buttons are only active when a Studio project is associated with the current Nuxeo server.
- You must have **Administrator** access for some features.
- **Dev Mode** must be activated to benefit from the **Hot Reload** feature.
- [**CORS config**](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_cross-origin-resource-sharing-cors_index) must be activated in your Nuxeo server to connect to your repository on API Playground.
- Some features may not behave correctly in **Incognito/Private** mode.
- Designer Live Preview with HTML imports is [currently unavailable](https://bugs.chromium.org/p/chromium/issues/detail?id=803115) in Chrome.

## Feedback

Please feel free give us your feedback and suggestions through our [feedback portal](https://portal.prodpad.com/40c295d6-739d-11e7-9e52-06df22ffaf6f).
