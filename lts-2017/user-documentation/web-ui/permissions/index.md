---
"ft:title": "Managing Permissions"
"ft:originId": "nuxeo_userdoc_910_permissions_index"
---
<!-- source: userdoc\910\permissions\index.html -->

A permission is a rule to grant access to a user or set of users to a Nuxeo document. User has a view in the dashboard where he can see the documents on which a permission is set. Managing permissions means granting or denying access permissions in a document or folder.

Some permissions are granted automatically, for example when you create a workflow and grant access to a user on a document for the entire workflow or a particular task.

## Permissions Overview

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Permission</th>
<th>Actions in Workspaces</th>
<th>Actions in Sections</th>
</tr>
</thead>
<tbody>
<tr>
<td>Read</td>
<td><ul><li>Consult content</li> <li>Comment documents</li> <li>Tag documents</li> <li>Collect content</li> <li>Follow content</li></ul></td>
<td><ul><li>Consult content</li> <li>Comment documents</li> <li>Tag documents</li> <li>Follow content</li></ul></td>
</tr>
<tr>
<td>Edit</td>
<td><ul><li>Create documents</li> <li>Edit documents</li> <li>Add / remove relations</li> <li>Start a workflow</li> <li>Delete documents</li> <li>+ Read actions</li></ul></td>
<td><ul><li>Create sections</li> <li>Approve/reject pending publications</li> <li>Unpublish documents</li> <li>Delete sub-sections</li> <li>+ Read actions</li></ul></td>
</tr>
<tr>
<td>Manage everything</td>
<td><ul><li>Manage permissions</li> <li>Set alerts to other users</li> <li>Apply a preset look on documents</li> <li>Manage deleted documents</li> <li>Define publication targets</li> <li>+ Edit actions</li> <li>+ Read actions</li></ul></td>
<td><ul><li>Manage permissions</li> <li>Set alerts to other users</li> <li>Apply a preset look on documents</li> <li>Manage deleted documents</li> <li>+ Edit actions</li> <li>+ Read actions</li></ul></td>
</tr>
<tr>
<td>Can ask for publishing</td>
<td></td>
<td>Submit documents for publishing</td>
</tr>
</tbody>
</table>

## Managing Permissions on Content

### Granting Permissions to the Application Users and Groups

To add a permission, at the root of a workspace, a folder or a document, click on the **Permission** tab **New Permission** and fill in the popup form.

The new permission is displayed in the **Permissions defined locally** part of the screen.

<img src="../images/add_permission_popup_web-ui.png" alt="image" width="350">

### Granting Permissions to External Users (Instant Share)

You can share documents and folders with people that don't usually have access to the application, using their email.

In the **Permissions Assigned to External Users** part of the screen, click **New** and fill in the popup form. The external person is sent an email notification that contains the link to the document or space. They can access the application only by clicking that link.

<img src="../images/permissions_external_share_popup_web-ui.png" alt="image" width="350">

**Notes:**

- You can only grant a temporary access to external users.
- External users are not created a user account on the application. They do not have login / password credentials. They can only use the link that is sent to them to access the application.
- External users have access to the content that was shared with them (either documents or workspaces and their content) and the Search tab.
- External users do not benefit from the following features: A personal workspace and the Home tab and its features (dashboard, alerts, users / groups search, etc.).

### Editing Permissions

To edit a permission click on ![image](../images/edit-icon_web-ui.png) next to it, from there you can modify the permission and/or the date frame.

### Deleting Permissions

To delete a permission click on ![image](../images/delete_web-ui.png) next to the permission you want to delete, click **Ok** on the confirmation popup.

<img src="../images/delete_permission_popup_web-ui.png" alt="image" width="350">

**Want to add your own access rights?**

- [Add a new Permission in the UI](https://docs.hyland.com/access?ft:originId=nuxeo_studio_add-a-new-permission-in-the-ui_index)
- [How to Grant the Edit Permission without the Remove Permission](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_how-to-grant-the-edit-permission-without-the-remove-permission_index)
