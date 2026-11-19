---
"ft:title": "Nuxeo Dev Tools Extension"
"prodname": "Nuxeo"
"component": "Tools for the Nuxeo Platform"
"vrm_release": "LTS 2019"
"ft:locale": "en-US"
"ArchiveStatus": "Archived"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-dev-tools-extension_index"
---
<!-- source: nxdoc\1010\nuxeo-dev-tools-extension\index.html -->

The Nuxeo Dev Tools browser extension places some of the more commonly performed actions in the Nuxeo Platform at the administrator's fingertips in a popup window in Google Chrome or Mozilla Firefox.

<img src="images/nuxeo-dev-tools-extension.png" alt="Nuxeo Dev Tools extension" width="600">

!!! Tip
    Watch the related courses on Hyland University

    - [Video on the Nuxeo Browser Extension](https://university.hyland.com/courses/e4037)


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
$ npm install
$ gulp build:<browser>
# or
$ npm run build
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

- Chrome Omnibox - search for documents without even opening the extension.

    - In the Chrome URL field, enter `nx` then hit tab. This will activate the **Nuxeo Dev Tools** omnibox.
    - Entering the correct path or GUID of an existing document will open the document JSON in a separate tab.
    - Entering plain text will perform a full-text search or you can enter an NXQL query.
    - Searches return the first 5 results in a dropdown window from the omnibox.

        <img src="images/omnibox.gif" alt="Chrome Omnibox search" width="600">

- Link to our Customer Feedback Portal from the About page. You can vote for requested features or even suggest your own, anonymously if you wish.

### Hot Reload

By using hot reload, the modifications done on your Studio project will be visible in Web UI.

1. Install the extension, as explained in the section Building from GitHub
2. Make sure the Dev mode is enabled by checking your `nuxeo.conf` file (`org.nuxeo.dev=true` should be enabled)
3. Start your Nuxeo instance.<br>
4. Modify your Studio Project.
5. Go to your running server.
6. In the extension bar, open the Nuxeo Dev Tools extension.
7. In the pop-up window, click on **Hot Reload**.<br> Your server is restarted with the modifications done on your Studio project.

## Limitations

- Multiple Nuxeo projects are not supported.
- The extension is only active when a Nuxeo instance in the current active tab.

!!! Caution
    **Learn more:**

    - The Hot Reload and Go To Studio buttons are only active when a Studio project is associated with the current Nuxeo server. **You must have Administrator access and Dev Mode should be activated**.
    - [CORS config](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_cross-origin-resource-sharing-cors_index) must be activated in your Nuxeo server in order to connect to your repository on API Playground.


## Feedback

You can also give us your feedback and suggestions through our [feedback portal](https://portal.prodpad.com/40c295d6-739d-11e7-9e52-06df22ffaf6f).
