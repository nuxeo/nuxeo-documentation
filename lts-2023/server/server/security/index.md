---
"ft:title": "Security"
"ft:originId": "nuxeo_nxdoc_2023_security_index"
---
<!-- source: nxdoc\2023\security\index.html -->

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
<td><ul><li>Consult content</li> <li>Comment documents</li> <li>Collect content</li> <li>Follow content</li></ul></td>
<td><ul><li>Consult content</li> <li>Comment documents</li> <li>Follow content</li></ul></td>
</tr>
<tr>
<td>ReadWrite</td>
<td><ul><li>Create documents</li> <li>Edit documents</li> <li>Tag documents</li> <li>Add / remove relations</li> <li>Start a workflow</li> <li>Delete documents</li> <li>+ Read actions</li></ul></td>
<td><ul><li>Create sections</li> <li>Tag documents</li> <li>Unpublish documents</li> <li>Delete sub-sections</li> <li>+ Read actions</li></ul></td>
</tr>
<tr>
<td>Everything</td>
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

## Granting Permissions to the Application Users and Groups

To add a permission, at the root of a workspace, a folder or a document, click on the **Permission** tab **New Permission** and fill in the popup form.

The new permission is displayed in the **Permissions defined locally** part of the screen.

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/permissions/add_permission_popup_web-ui.png" alt="image" width="350"> -->

## Granting Permissions to External Users (Instant Share)

Granting permissions via Instant Share makes it possible to share content with external users who do not have access to the platform.<br>

An existing user can give permissions to external users on a workspace, folder, document, etc. Therefore, external users receive an email with a link to access a specific document or space. When users click the link and access the content that was shared with them, they can act on it depending on the [permissions](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_permissions_index) set for them.

!!! Tip
    External users can also access the **Search** menu, which can be useful when navigating through lots of documents in a whole workspace, for example.


**To grant permissions to external users via Instant Share:**

1. Open the workspace, folder or document you want to share.
2. Open the **Permissions** tab.

    <img src="../images/dacb5f5f-de69-406e-a93a-073f7a10c193.png" alt="Managing Permissions - Permissions tab.png" width="650">

3. From the **Permissions assigned to external users** section, click on the **New** button.

    !!! Tip
        Permissions already set to external users display in this area.


4. Fill in the following information:

    - **Email** of the external user (directly type it over the example)
    - **Right** granted (Read, ReadWrite or Everything: see [Permissions](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_permissions_index) for more information)
    - **From/To**: start and end dates of the granting
    - **Notification email**: you can leave the message by default or customize it here. (*optional*)


You can share documents and folders with people that don't usually have access to the application, using their email.

In the **Permissions Assigned to External Users** part of the screen, click **New** and fill in the popup form. The external user receives an email notification that contains the link to the document or space. They can access the application only by clicking that link.

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/permissions/permissions_external_share_popup_web-ui.png" alt="image" width="350"> -->

**Notes:**

- You can only grant a temporary access to external users.
- External users have not created a user account on the application. They do not have login / password credentials. They can only use the link that is sent to them to access the application.
- External users have access to the content that was shared with them (either documents or workspaces and their content) and the Search tab.
- External users do not benefit from the personal workspace, the Home tab and their features (dashboard, alerts, users / groups search, etc.).

1. Click on the:

    - **Cancel** icon to cancel the granting of the access
    - **Create** icon to grant access to the external user
    - **Create and add another** icon to grant access to the user and directly re-open the popup for granting access to another user


When created, the granted access is saved and displayed in the **Permissions assigned to external users** section. The external user you granted permissions to receives an email with a link to access the desired document(s).

At this stage, you can click on the:

- **Edit** icon to display the **Update Permission** popup and update the needed information .
- **Send again** icon to send the permission again to the external user .
- **Delete** icon to remove the already recorded permission of the external user.

<img src="../images/f95b8d04-3786-46fe-90b5-17a82aea105b.png" alt="Managing Permissions - Actions.png" width="650">

**To access the Nuxeo Platform as an external user:**

1. Open your mailbox. <br> There you can find an email sent by a Nuxeo user granting you access to a specific document/space.
2. Click on the hyperlink to access the platform and the content. <br> At this stage, your web browser opens on the Nuxeo Platform and directly places you on the content you have permission on. Depending on the set [permissions](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_permissions_index), you can now view and/or act on the content and use the **Search** menu to navigate through the documents you have access to.

!!! Note
    You do not benefit from the **Home** menu and its features (dashboard, alerts, users/groups search, etc.).


## Editing Permissions

To edit a permission click on <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/edit-icon_web-ui.png) --> next to it, from there you can modify the permission and/or the date frame.

## Deleting Permissions

To delete a permission click on <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/delete_web-ui.png) --> next to the permission you want to delete, click **Ok** on the confirmation popup.

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/permissions/delete_permission_popup_web-ui.png" alt="image" width="350"> -->

## Blocking Rights Inheritance

The rights that are granted or denied in a space are applied to the space's content, including its sub-spaces. You thus have the same rights in the sub-spaces as in the parent space. That is called rights inheritance.

You can block this inheritance. It enables you to block the access of a sub-workspace to the workspace's users, for instance, or to deeply modify the access rights in the sub-workspace.

**To block rights inheritance:**

1. Click on the **Permissions** tab of the space of which you want to the access rights. The Access Rights sub-tab is displayed.
2. Click on the **Block** button located under the **PERMISSIONS INHERITED FROM UPPER LEVELS** table.

    Now that only local permissions are applied, any change made on parent document won't affect the access conditions to this document. You and the administrators will be added to local permissions.

3. You can now grant access rights to specific users.
