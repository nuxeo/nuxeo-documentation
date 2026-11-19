---
"ft:title": "Nuxeo Mobile"
"ft:originId": "nuxeo_nxdoc_910_nuxeo-mobile_index"
---
<!-- source: nxdoc\910\nuxeo-mobile\index.html -->

The Nuxeo mobile application lets you access content stored in Nuxeo Platform servers on your phone. It provides a seamless experience on essential features such as searching, browsing and managing favorite documents. Available for iOS and Android.

## Requirements

### iPhone Requirements

The Nuxeo mobile application is available for iPhones SE, 5/5c/5s, 6/6+, 7/7+, 8/8+ and X with a minimum version of iOS 8 required.

### Android Requirements

The minimum required version of Android 4.4.

### Nuxeo Platform Requirements

#### Nuxeo Platform Versions

The Nuxeo mobile application is compliant with all Nuxeo Platform versions as of LTS 2015 HF12.

See the Limitations section for previous hotfixes of Nuxeo Platform LTS 2015.

#### OAuth 2 Configuration

Since Nuxeo Platform 9.2, the Nuxeo mobile application uses an OAuth 2 flow to authorize against the platform. If not already done, you need to [register](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_using-oauth2_index) an OAuth 2 client on your Nuxeo Platform with the following attributes:

- Name: Nuxeo Mobile
- Client Id: `nuxeo-mobile`
- Redirect URIs: `nuxeo://authorize`

## Installation

The Nuxeo **iOS** application can be installed from the [Apple Store](https://itunes.apple.com/app/apple-store/id1103802613?mt=8).

The Nuxeo **Android** application can be installed from [Google Play](https://play.google.com/store/apps/details?id=com.nuxeomobile).

## Functional Overview

The Nuxeo application allows you to authenticate against a Nuxeo server, browse and search the Nuxeo repository. In addition, you can manage your favorite documents and access your shared/personal collections. All features listed below are available using the side ("burger") menu.

<img src="../images/mobile-menu.png" alt="image" width="200">

### Authenticating

Once the application is installed and opened, indicate the Nuxeo server you want to connect to by filling the HTTP information. For example `http://NUXEO_SERVER/nuxeo`. As soon as the server is detected, the login page is displayed. Depending on your server configuration, it is the default one or your customized login page providing authentication through CAS, OpenID or another authentication system.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="../images/mobile-connection.png" alt="" width="200"></strong></th>
<th><strong><img src="../images/mobile-login-page.png" alt="" width="200"></strong></th>
</tr>
</thead>
</table>

### Browsing Content

The **Browse** menu enables you to browse your documents. The thumbnail of the document is displayed whenever it's available, just like on the regular web user interface (see the Limitations section). Otherwise an icon is displayed. Tap to enter the workspace or see the document. Actions on documents are available by **sliding**:

- Share
- Add to/Remove from favorites (see below for details)
- Add to Collections

<img src="../images/mobile-actions-sliding.png" alt="image" width="200">

For any non folderish document, such as notes and files typically, some information is displayed on the view layout:

- The document thumbnail if available or the preview of content for notes
- The filename and size of the attached file if any
- The creation date, creator username, version, state and list of contributors

If the PDF preview is available, tap the thumbnail zone to preview it. If the document is a text document with several pages, you can navigate through it.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="../images/mobile-browse.png" alt="" width="200"></strong></th>
<th><strong><img src="../images/mobile-document-view.png" alt="" width="200"></strong></th>
<th><strong><img src="../images/mobile-document-preview.png" alt="" width="200"></strong></th>
</tr>
</thead>
</table>

!!! Tip
    When previewing a document, you can hide the top bar by taping the screen.


### Search

The **Search** menu enables you to query documents on their title and content, by performing a full-text search. A list of matching documents is provided and you can directly have access them. Once on a document, tap the back icon to go back to search results.

<img src="../images/mobile-search.png" alt="image" width="200">

### Favorites

You are able to mark as favorite the list of documents you are interested in. "Add to" and "Remove from" favorites actions are available for all document types whether the document is folderish or not. Select the "..." action available on the toolbar. Favorite documents are available directly from the **Favorites** menu.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="../images/mobile-favorites.png" alt="" width="200"></strong></th>
<th><strong><img src="../images/mobile-add-favorite.png" alt="" width="200"></strong></th>
<th><strong><img src="../images/mobile-remove-favorite.png" alt="" width="200"></strong></th>
</tr>
</thead>
</table>

### Recently Viewed

The **Recently Viewed** entry displays the last 20 documents viewed on your Nuxeo Mobile application. From this entry you can tap on a document to enter a workspace or display the document. Actions on documents are available by **sliding** to share, add to your favorites or add a document to a collections.

<img src="../images/mobile-recently-viewed.png" alt="image" width="200">

### Collections

The dedicated menu entry enables you to directly access collections: Shared and Personal. Personal collections have been created by yourself and Shared collections are collections where you have been granted at least read permissions.

Browsing your repository, you can add a document to one or several collections. Once you have selected the list of collections, you can view them and uncheck some.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="../images/mobile-collections.png" alt="" width="200"></strong></th>
<th><strong><img src="../images/mobile-select-collections.png" alt="" width="200"></strong></th>
<th><strong><img src="../images/mobile-view-selected-collections.png" alt="" width="200"></strong></th>
</tr>
</thead>
</table>

### Share / Open in

You are able to **share** any document through messages, mail, Slack, Twitter, Facebook.... any available application on your phone for that purpose. The **Share** button is available on the toolbar of the document view, next to the filename.

<img src="../images/mobile-share-action.png" alt="image" width="200">

In addition, you are able to **Open directly** documents on your phone by downloading them first and then choose the action that you want. To do so click on the **Download** button below the thumbnail view.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="../images/mobile-open-in-download.png" alt="" width="200"></strong></th>
<th><strong><img src="../images/mobile-open-action.png" alt="" width="200"></strong></th>
</tr>
</thead>
</table>

### Personal Workspace

The personal workspace menu gives you a direct access to your collections and personal documents.

### Offline mode

When your phone loses network connection or when you turn it on airplane mode, an offline mode is now available.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="../images/mobile-offline-mode.png" alt="" width="200"></strong></th>
<th><strong><img src="../images/mobile-offline-mode-refresh.png" alt="" width="200"></strong></th>
</tr>
</thead>
</table>

## Limitations

### Nuxeo Platform LTS 2015 with Hotfix 12

Yet there are two limitations when running against Nuxeo LTS 2015 with hotfix 12, aka. Nuxeo 7.10-HF12:

- It is not possible to mark a document as Favorite from the mobile app but you can have access to documents marked as favorites from the web UI.
- Preview isn't available for the Picture and Video document types nor for the File type with PDF content. A simple file icon is displayed instead. To allow previewing these types of documents you can add the following [XML contribution](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-contribute-to-an-extension_index) to your Nuxeo instance:

        <?xml version="1.0"?>
        <component name="com.my.company.authChainContrib">

          <require>org.nuxeo.ecm.platform.ui.web.auth.WebEngineConfig</require>

          <extension
            target="org.nuxeo.ecm.platform.ui.web.auth.service.PluggableAuthenticationService"
            point="chain">
            <authenticationChain>
              <plugins>
                <plugin>BASIC_AUTH</plugin>
                <plugin>TOKEN_AUTH</plugin>
                <plugin>FORM_AUTH</plugin>
                <plugin>WEBENGINE_FORM_AUTH</plugin>
                <plugin>ANONYMOUS_AUTH</plugin>
                <plugin>WEBSERVICES_AUTH</plugin>
              </plugins>
            </authenticationChain>
          </extension>

        </component>


### Nuxeo Platform LTS 2015 until Hotfix 11 Included

If you run the mobile application against a Nuxeo Platform LTS 2015 instance with hotfixes inferior to HF12 installed, it will work but in degraded mode:

- Authentication: Only basic default authentication is available.
- Browsing:

    - No thumbnails are available in the document listing.
    - No preview is available except for Note documents.
