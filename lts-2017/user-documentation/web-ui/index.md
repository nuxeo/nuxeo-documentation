---
"ft:title": "Web UI"
"prodname": "Nuxeo"
"component": "User Documentation"
"vrm_release": "LTS 2017"
"ft:locale": "en-US"
"ArchiveStatus": "Archived"
"ft:originId": "nuxeo_userdoc_910_web-ui_index"
---
<!-- source: userdoc\910\web-ui\index.html -->

!!! Tip
    Follow the related [video course and exercises](https://university.hyland.com/courses/e4051) on Hyland University.


## Functional Overview

Nuxeo Web UI is a responsive application with three main layout regions:

<img src="images/web_ui.png" alt="image" width="650">

1. The header toolbar
2. The side menu
3. The main view

### Header Toolbar

<img src="images/header_toolbar.png" alt="image" width="650">

1. **Domain**: The title of the selected page / document.
2. **Sub-Views**: The sub-views available.
3. **Quick search**: Search by keywords or users.

### Side Menu

The menu displays different tabs. Clicking on one of them will open a side panel with the content of the tab selected: browsing options are on the first left column, content to browse on the second and content to view on the main area. We will see the description of the main area on the last part of this section.

<img src="images/web_ui_with_side_panel.png" alt="image" width="650">

This new pattern allows to start browsing without changing the context of work.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><img src="images/dashboard_home.png" alt=""></th>
<th><strong>Dashboard:</strong> Displays the dashboard</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="images/browse.png" alt=""></td>
<td><strong>Browse:</strong> Shows the navigation tree to let you browse your content</td>
</tr>
<tr>
<td><img src="images/recently_viewed.png" alt=""></td>
<td><strong>Recently Viewed:</strong> Shows the 10 last documents viewed</td>
</tr>
<tr>
<td><img src="images/searches.png" alt=""></td>
<td><strong>Search Filters:</strong> Search content using full text and metadata</td>
</tr>
<tr>
<td><img src="images/expired.png" alt=""></td>
<td><strong>Expired Queue:</strong> Queue displaying expired documents</td>
</tr>
<tr>
<td><img src="images/tasks.png" alt=""></td>
<td><strong>Tasks:</strong> Shows the list of pending workflow tasks</td>
</tr>
<tr>
<td><img src="images/favorites.png" alt=""></td>
<td><strong>Favorites:</strong> The list of documents added to Favorites</td>
</tr>
<tr>
<td><img src="images/collections.png" alt=""></td>
<td><strong>Collections:</strong> The list of collections you can access</td>
</tr>
<tr>
<td><img src="images/personal_space.png" alt=""></td>
<td><strong>Personal Space:</strong> Access to your personal workspace, which is the default location for your Favorites and Collections folders</td>
</tr>
<tr>
<td><img src="images/clipboard.png" alt=""></td>
<td><strong>Clipboard:</strong> Clipboard to copy and move documents</td>
</tr>
<tr>
<td><img src="images/user_menu.png" alt=""></td>
<td><strong>User Settings:</strong> Displays a <strong>Themes</strong> tab to manage branding and possibly other tabs depending on Nuxeo addons installed. For instance when Nuxeo Drive is installed a <strong>Drive</strong> tab is available to manage the user&#x27;s synchronization roots.</td>
</tr>
<tr>
<td><img src="images/administration.png" alt=""></td>
<td><strong>Administration:</strong> Displays the <strong>Administration</strong> tab.</td>
</tr>
</tbody>
</table>

### Main View

The main view display depends on what has been selected on the side menu. The main view will usually show lists of documents or a document and its details. Lists of documents are presented in a table that proposes different functionalities like infinite scroll instead of pagination, faceted filters in the header, easy columns selection with persistence of the user's choice and a great visibility of selected elements.

At the top of the main view toolbars are displayed according to the content being displayed:

**Document Actions**: Displays actions available for the current document

<img src="images/document_toolbar.png" alt="image" width="650">

**Results Actions**: Displays actions available for the current result listing

<img src="images/results_toolbar.png" alt="image" width="77">

A create button <img src="images/create_button.png" alt="image" width="20"> is also permanently displayed at the bottom right corner of the main view the to let you create or import documents from anywhere in the application.
