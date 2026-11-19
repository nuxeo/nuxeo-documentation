---
"ft:title": "Web UI User Documentation"
"prodname": "Nuxeo"
"component": "User Documentation"
"vrm_release": "LTS 2023"
"ft:locale": "en-US"
"ft:originId": "nuxeo_userdoc_2023_web-ui_index"
---
<!-- source: userdoc\2023\web-ui\index.html -->

!!! Tip
    **Hyland University:** Watch the related course on Hyland University:<br> [Getting Started with Nuxeo Web UI](https://university.hyland.com/courses/e4051).

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/university/university-webui.png" alt="image" width="450"> -->


Nuxeo Web UI is a responsive application with three main layout regions:

1. The side menu
2. The main view
3. The header toolbar

<img src="images/be681297-17de-47f5-88f2-6520e3ee3021.png" alt="Functional Overview" width="650">

## Header Toolbar

<img src="images/eb1727bb-f8d1-47d9-a4e5-a8c12d395afb.png" alt="Functional overview header" width="650">

1. **Domain**: The title of the selected page / document.
2. **Sub-Views**: The sub-views available.
3. **Document Actions**: Actions to be performed on the current document.
4. **Quick search**: Search by keywords or users.

## Side Menu

The menu displays different tabs. Clicking on one of them will open a side panel with the content of the tab selected: browsing options are on the first left column, content to browse on the second and content to view on the main area. We will see the description of the main area on the last part of this section.

<img src="images/f5164570-ca46-481c-9066-6d9069678892.png" alt="Functional overview side menu" width="650">

This new pattern allows to start browsing without changing the context of work.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><img src="images/6945051c-0de3-4235-8af9-792f84a10a03.png" alt="Dashboard Home"></th>
<th><br> <strong>Dashboard:</strong> Displays the dashboard</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="images/d2ffbd05-411b-43d8-8ca5-a1304c985319.png" alt="Browse Side Menu"></td>
<td><br> <strong>Browse:</strong> Shows the navigation tree to let you browse your content</td>
</tr>
<tr>
<td><img src="images/4e851002-00cf-4cea-bfde-f1ca1a44025f.png" alt="Recently Viewed Side Menu"></td>
<td><br> <strong>Recently Viewed:</strong> Shows the 10 last documents viewed</td>
</tr>
<tr>
<td><img src="images/017b892a-12b9-4ab3-98eb-7b4da8db8d47.png" alt="Searches Side Menu"></td>
<td><br> <strong>Search Filters:</strong> Search content using full text and metadata</td>
</tr>
<tr>
<td><img src="images/ff15f0b2-5dc1-443c-8129-c698092fe987.png" alt="Expired Side Menu"></td>
<td><br> <strong>Expired Queue:</strong> Queue displaying expired documents</td>
</tr>
<tr>
<td><img src="images/af27a311-732a-43fc-8acc-255cb3122e08.png" alt="Assets Side Menu"></td>
<td><br> <strong>Assets:</strong> Search multimedia files (pictures, audio and video).</td>
</tr>
<tr>
<td><img src="images/72e22374-dcd7-4fef-9587-69d331fe0515.png" alt="Tasks Searches Side Menu "></td>
<td><br> <strong>Tasks:</strong> Shows the list of pending workflow tasks</td>
</tr>
<tr>
<td><img src="images/dae49b7f-0415-4517-8193-20c24bbc2494.png" alt="Favorites Side Menu"></td>
<td><br> <strong>Favorites:</strong> The list of documents added to Favorites</td>
</tr>
<tr>
<td><img src="images/2170d4f0-fea2-4891-b15e-94ae22df2773.png" alt="Collections Side Menu"></td>
<td><br> <strong>Collections:</strong> The list of collections you can access</td>
</tr>
<tr>
<td><img src="images/b8e216fa-da23-4c6c-bb91-2277eb2dd4cd.png" alt="Personal Space Side Menu"></td>
<td><br> <strong>Personal Space:</strong> Access to your personal workspace, which is the default location for your Favorites and Collections folders</td>
</tr>
<tr>
<td><img src="images/c2cd829c-35e8-4391-aae2-9f47bcc2a41d.png" alt="Clipboard Side Menu"></td>
<td><br> <strong>Clipboard:</strong> Clipboard to copy and move documents</td>
</tr>
<tr>
<td><img src="images/a43671a8-e0ab-45da-be51-a914359ae971.png" alt="Trash Search Side Menu"></td>
<td><br> <strong>Trash:</strong> Search deleted documents using full text and metadata</td>
</tr>
<tr>
<td><img src="images/00a08f4c-f5d5-4244-acfb-827b621fb539.png" alt="Administration Side Menu"></td>
<td><br> <strong>Administration:</strong> Displays the <strong>Administration</strong> tab when the user is an administrator</td>
</tr>
<tr>
<td><img src="images/d5ccc84d-6e91-4b42-9c97-62abc4f3d961.png" alt="User Settings Side Menu"></td>
<td><br> <strong>User Settings:</strong> Displays a <strong>Themes</strong> tab to manage branding and possibly other tabs depending on Nuxeo addons installed. For instance when Nuxeo Drive is installed a <strong>Drive</strong> tab is available to manage the user&#x27;s synchronization roots.</td>
</tr>
</tbody>
</table>

## Main View

The main view displayed depends on what has been selected on the side menu. The main view will usually show lists of documents or a document and its details. Lists of documents are presented in a table that proposes different functionalities like infinite scroll instead of pagination, faceted filters in the header, easy columns selection with persistence of the user's choice and a great visibility of selected elements.

At the top of the main view toolbars are displayed according to the content being displayed:

**Document Actions**: Displays actions available for the current document

<img src="images/161bd276-c70c-4397-85aa-febbe96686e6.png" alt="Document Toolbar" width="450">

**Results Actions**: Displays actions available for the current result listing

<img src="images/02e544ea-2d35-4f42-ac74-1bdbb3ad616e.png" alt="Results toolbar" width="77">

A create button <img src="images/2b093e23-6ed6-4228-943b-9b4655df9273.png" alt="Create Button" width="20"> is also permanently displayed at the bottom right corner of the main view to let you create or import documents from anywhere in the application.
