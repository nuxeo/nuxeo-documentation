---
"ft:title": "Nuxeo Mobile"
"prodname": "Nuxeo"
"component": "Client Applications"
"vrm_release": "Current"
"ft:locale": "en-US"
"ArchiveStatus": "Archived"
"ft:originId": "nuxeo_client-apps_nuxeo-mobile_index"
---
<!-- source: client-apps\nuxeo-mobile\index.html -->

!!! Caution
    The Nuxeo Mobile application is deprecated.


The [Nuxeo mobile](https://www.nuxeo.com/products/mobile/) application lets you access content stored in Nuxeo Platform servers on your phone. It provides a seamless experience on essential features such as searching, browsing and managing favorite documents. Available for iOS and Android.

## Requirements

### iPhone

The Nuxeo mobile application is available for iPhones SE, 5/5c/5s, 6/6+, 7/7+, 8/8+ and X with a minimum version of iOS 8 required.

### Android

The minimum required version of Android 4.4.

### Nuxeo Platform

#### Nuxeo Platform Versions

The Nuxeo mobile application is compliant with all Nuxeo Platform versions as of LTS 2015 HF12.

See the Limitations section for previous hotfixes of Nuxeo Platform LTS 2015.

#### OAuth 2 Configuration

Since Nuxeo Platform 9.2, the Nuxeo mobile application uses an OAuth 2 flow to authorize against the platform. If not already done, you need to register an OAuth 2 client on your Nuxeo Platform with the following attributes:

- Name: Nuxeo Mobile
- Client Id: `nuxeo-mobile`
- Redirect URIs: `nuxeo://authorize`

## Installation

The Nuxeo **iOS** application can be installed from the [Apple Store](https://itunes.apple.com/app/apple-store/id1103802613?mt=8).

The Nuxeo **Android** application can be installed from [Google Play](https://play.google.com/store/apps/details?id=com.nuxeomobile).

## Functional Overview

The Nuxeo application allows you to authenticate against a Nuxeo server, browse and search the Nuxeo repository. In addition, you can manage your favorite documents and access your shared/personal collections. Finally, you can start and process workflows tasks on your assets. All features listed below are available using the side ("burger") menu.

<img src="images/02542a71-a2e3-4dec-89bd-1a4aa53792b1.png" alt="Mobile Menu" width="200">

### Authenticating

Once the application is installed and opened, indicate the Nuxeo server you want to connect to by filling the HTTP information. For example `http://NUXEO_SERVER/nuxeo`. As soon as the server is detected, the login page is displayed. Depending on your server configuration, it is the default one or your customized login page providing authentication through CAS, OpenID or another authentication system.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="images/cafb4592-0a06-4373-863c-297e13d71347.png" alt="Mobile Connection" width="200"></strong></th>
<th><strong><img src="images/d708e300-680a-4332-8bcf-b668eb6f26dc.png" alt="Mobile Login Page" width="200"></strong></th>
</tr>
</thead>
</table>

### Browsing Content

The **Browse** menu enables you to browse your documents. The thumbnail of the document is displayed whenever it's available, just like on the regular web user interface (see the Limitations section). Otherwise an icon is displayed. Tap to enter the workspace or see the document. Actions on documents are available by **taping the overflow button**:

- Share
- Add to/Remove from favorites
- Add to Collections
- Start Process

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="images/723f8305-2a9e-45dd-ac90-9cc1e1f6b783.jpg" alt="Mobile Actions Overflow" width="200"></strong></th>
<th><strong><img src="images/94f5a226-a875-4469-b798-5a90644736c9.png" alt="Mobile Actions Overflow Menu" width="200"></strong></th>
</tr>
</thead>
</table>

For any non folderish document, such as notes and files typically, some information is displayed on the view layout:

- The document thumbnail if available or the preview of content for notes
- The filename and size of the attached file if any
- The creation date, creator username, version, state and list of contributors

If the PDF preview is available, tap the thumbnail zone to preview it. If the document is a text document with several pages, you can navigate through it.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="images/59cee105-d60c-4b86-806d-2ae530f3ac93.jpg" alt="Mobile Browse" width="210"></strong></th>
<th><strong><img src="images/e13b65e4-b5ae-40ea-b266-b41b82a80535.png" alt="Mobile Document View" width="200"></strong></th>
<th><strong><img src="images/642becf6-9504-4872-8ee5-f86c1942ff46.png" alt="Mobile Document Preview" width="200"></strong></th>
</tr>
</thead>
</table>

!!! Tip
    When previewing a document, you can hide the top bar by taping the screen.


Browsing documents can be made with list view or grid view, allowing to better preview thumbnails. Finally, folder or collection content, as well as search results can be sorted by alphabetical order ('title') or modification date.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="images/4a958393-6ad3-44f7-8fd4-850a21c3f247.png" alt="Mobile Browse Grid" width="200"></strong></th>
<th><strong><img src="images/abdabea3-eb03-4eec-9e63-3fc93f4a8858.png" alt="Mobile Browse Sort" width="200"></strong></th>
</tr>
</thead>
</table>

!!! Tip
    Tapping a sort order twice switches between ascendant and descendant sort order


### Search

The **Search** menu enables you to query documents on their title and content, by performing a full-text search. A list of matching documents is provided and you can directly have access them. Once on a document, tap the back icon to go back to search results.

<img src="images/b7d7293e-78cf-456b-b6b8-75be16b5e660.jpg" alt="Mobile Search" width="200">

### Favorites

You are able to mark as favorite the list of documents you are interested in. "Add to" and "Remove from" favorites actions are available for all document types whether the document is folderish or not. Select the "..." action available on the toolbar. Favorite documents are available directly from the **Favorites** menu.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="images/b7333bef-f753-407a-a2c9-a97f588083fe.png" alt="Mobile Favorites" width="200"></strong></th>
<th><strong><img src="images/7636b6df-d9a2-4669-a59b-904cf58f7936.png" alt="Mobile Add Favorite" width="200"></strong></th>
<th><strong><img src="images/1f709d2d-08c4-4dfd-b5b2-5479f6ff21f6.png" alt="Mobile Remove Favorite" width="200"></strong></th>
</tr>
</thead>
</table>

### Recently Viewed

The **Recently Viewed** entry displays the last 20 documents viewed on your Nuxeo Mobile application. From this entry you can tap on a document to enter a workspace or display the document. Actions on documents are available by **sliding** to share, add to your favorites or add a document to a collections.

<img src="images/220f2d30-3271-4e55-a59d-3c436c4ba838.png" alt="Mobile Recently Viewed" width="200">

### Collections

The dedicated menu entry enables you to directly access collections: Shared and Personal. Personal collections have been created by yourself and Shared collections are collections where you have been granted at least read permissions.

Browsing your repository, you can add a document to one or several collections. Once you have selected the list of collections, you can view them and uncheck some.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="images/871e1b5f-210b-495a-a336-454874c2ae1d.png" alt="Mobile Collections" width="200"></strong></th>
<th><strong><img src="images/5eb75da0-6859-4ac8-a8ec-9cc7e9965a60.jpg" alt="Mobile Collections JPG" width="200"></strong></th>
<th><strong><img src="images/9a607995-e8b8-4f2d-9998-42bfb72551c1.png" alt="Mobile Collections Added" width="200"></strong></th>
</tr>
</thead>
</table>

### Capture of Documents

Documents such as images, videos, attachments can be shared to Nuxeo. On iOS, from the **Share** menu associated with a document, add the Nuxeo share destination. On android, the share extension is activated by default.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="images/f6e32747-3bb1-4f54-b26d-6846c1c5e718.png" alt="Mobile Capture Add Nuxeo" width="200"></strong></th>
<th><strong><img src="images/8b7709e3-0870-4d15-99f4-302cc9e74594.png" alt="Mobile Capture Share Photo" width="200"></strong></th>
<th><strong><img src="images/e6b4ea7a-8d30-4e53-ba16-0492f8d9a098.png" alt="Mobile Capture Share Photo Android" width="200"></strong></th>
</tr>
</thead>
</table>

When capturing a document in Nuxeo, the user can select her personal space (set by default) or browse folders to select the destination.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="images/46a1c41e-cfc7-49c1-8ee4-a030828427dd.png" alt="Mobile Capture Folder Selection" width="200"></strong></th>
<th><strong><img src="images/43db26be-d997-4ca7-a4fe-c9190a919291.png" alt="Mobile Capture Folder Done" width="200"></strong></th>
<th><strong><img src="images/4c77c6c8-26ed-4548-8c86-0797287d97e4.png" alt="Mobile Capture Done" width="200"></strong></th>
</tr>
</thead>
</table>

### Workflows

All Nuxeo documents evolve according to defined lifecycle. See [workflows](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_workflow_index) documentation for more details. On mobile, default serial and parallel workflows are implemented.

On documents, document lists or collections, access the contextual menu by clicking the overflow button and click on **Start Process** to choose the workflow type. When consulting a document with a task to process, a banner (black in the screenshot below) allows a direct access to the task screen.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="images/mobile-workflows-start-process.png" alt="" width="200"></strong></th>
<th><strong><img src="images/mobile-workflows-choose-type.png" alt="" width="200"></strong></th>
<th><strong><img src="images/mobile-workflows-asset-task-to-process.png" alt="" width="200"></strong></th>
</tr>
</thead>
</table>

The dedicated **Tasks** entry enables you to directly access the user tasks and process them. A definition of the task, as well as the deadline, participants and document link is displayed. Once mandatory fields are filled, the user can process it (approval, rejection, or any other action defined in this task).

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="images/a0bc8a70-0552-4945-8fc0-91bfcf14a053.png" alt="Mobile Workflow Start Process" width="200"></strong></th>
<th><strong><img src="images/aaa2c577-db14-43e7-a841-b56ccaa29f45.png" alt="Mobile Worfklow Task View" width="200"></strong></th>
<th><strong><img src="images/6d17fa9a-a39f-40c5-a8db-ce1d4f06d5b1.png" alt="Mobile Workflow Approve Reject" width="200"></strong></th>
</tr>
</thead>
</table>

### Share / Open in

You are able to **share** any document through messages, mail, Slack, Twitter, Facebook.... any available application on your phone for that purpose. The **Share** button is available on the toolbar of the document view, next to the filename.

<img src="images/08f0f3aa-975f-4f26-b66f-e62b480c8f72.png" alt="Mobile Share Action" width="200">

In addition, you are able to **Open directly** documents on your phone by downloading them first and then choose the action that you want. To do so click on the **Download** button below the thumbnail view.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="images/424be51f-df49-47b7-8cb7-3a07b724929d.png" alt="Mobile Open in Download" width="200"></strong></th>
<th><strong><img src="images/85464e22-7504-4023-8401-bea12fc162fd.png" alt="Mobile Open Action" width="200"></strong></th>
</tr>
</thead>
</table>

### Personal Workspace

The personal workspace menu gives you a direct access to your collections and personal documents.

### Offline Mode

When your phone loses network connection or when you turn it on airplane mode, an offline banner is displayed. However, assets aren't loaded nor accessible without connection.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><strong><img src="images/dc835e7a-6258-4c12-bc50-47e9322a3f27.png" alt="Mobile Offline Mode" width="200"></strong></th>
<th><strong><img src="images/f7e6a180-0273-42dc-b7ad-7e5551309feb.png" alt="Mobile Offline Mode Refresh" width="200"></strong></th>
</tr>
</thead>
</table>

## Limitations

### Nuxeo Platform LTS 2015 with Hotfix 12

Yet there are two limitations when running against Nuxeo LTS 2015 with hotfix 12, aka. Nuxeo 7.10-HF12:

- It is not possible to mark a document as Favorite from the mobile app but you can have access to documents marked as favorites from the web UI.
- Preview isn't available for the Picture and Video document types nor for the File type with PDF content. A simple file icon is displayed instead. To allow previewing these types of documents you can add the following XML contribution to your Nuxeo instance:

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

If you run the mobile application against a Nuxeo Platform LTS 2015 instance with hotfixes inferior to HF12 installed, it works but in degraded mode:

- Authentication: Only basic default authentication is available.
- Browsing:

    - No thumbnails are available in the document listing.
    - No preview is available except for Note documents.
