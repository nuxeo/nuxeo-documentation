---
"ft:title": "Administration"
"ft:originId": "nuxeo_userdoc_910_administration_index"
---
<!-- source: userdoc\910\administration\index.html -->

This Administration menu presents different submenus:

- Analytics
- Users & Groups
- Vocabularies
- Audit
- Cloud Services
- NXQL Search

## Analytics

This section of the Administration tab enables administrators to have information and statistics on how the application is used.

The default Activity subtabs are:

- **Document Distribution**: Provides statistics on the documents types, their size and counts.
- **Repository Content**: Provides statistics on the repository, the top downloads, the document created per week, etc. You can filter these statistics on a specific time period.
- **Search**: Provides statistics on the queries done by users and how search filters are used.
- **Workflow**: Provides statistics on tasks, like the average duration of a workflow, the actions per users, etc.

## Users and Groups

Only administrators and power users can create, edit and delete users and groups. They can create new users and groups, modify their properties or delete them. It is also possible to connect the Platform to an external directory (LDAP directory for instance). Users can only consult users and groups directories.

### Managing Users

By default, the Nuxeo Platform has one user, called Administrator, who is the administrator. You must use it to create new users and delegate them permissions.

!!! Tip
    Users must be at least in "administrators" or "members" group, or one of their sub-groups to be able to browse the application's content.


**Users's Parameters**

The whole set of information about users consists of the items below:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Username</td>
<td>The name the user will use to log in.</td>
</tr>
<tr>
<td>First name</td>
<td>First name of the user</td>
</tr>
<tr>
<td>Last name</td>
<td>Last name of the user</td>
</tr>
<tr>
<td>Company</td>
<td>Company or organization of the user</td>
</tr>
<tr>
<td>Email</td>
<td>email of the user This address is used for <a href="https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_910_collaborative-features_index">alerts</a>.</td>
</tr>
<tr>
<td>Password</td>
<td>User&#x27;s password</td>
</tr>
<tr>
<td>Password (Verify)</td>
<td>User&#x27;s password</td>
</tr>
<tr>
<td>Groups for this user</td>
<td>Groups of which the user is a member. User must be at least in &#x27;administrators&#x27; or &#x27;members&#x27; group, or one of their sub-groups.</td>
</tr>
</tbody>
</table>

<!--
Commenting this section until https://jira.nuxeo.com/browse/NXP-19778 is resolved
####Inviting a New User

Inviting a new user means creating a user account without setting its password, and having the user validate the invitation.

- To invite a user, go to **Administration** menu > **Users & Groups**. Click on the **New** button and fill in the user creation form and leave **Set user password** to unactive. </br>
  An invitation email is sent to the user at the email address you filled in. The user account is pending the user validation and the user account is not available in the user search results.
- To validate the invitation, click on the validation link in the invitation email. Define your password and click on the **Submit** button. You are redirected to the login page of the Nuxeo Platform: you can now log in and use the Platform.
-->

#### Creating a New User Account

When you create a new user account immediately, you choose and set the user's password.

To create a user, go to the **Administration** menu > **Users & groups**. Click on the **New** button and fill in the user creation form and active the **Set user password**.

!!! Tip
    If you need to create several users check the box **Create another** next to the **Create** button at the end of the creation form. The user is saved and the user creation form is displayed so you can immediately create another user.


The user can immediately connect to the Nuxeo application using his or her username and password.

#### Editing a User's Properties

Only administrators and power users can modify other users' properties. But every user can modify his own properties from their profile card in the **Users & Groups** menu.

You cannot edit the username, as it is the ID of the user on the application.

!!! Tip
    When you are using an external directory for users management, the Edit button is not displayed as you cannot edit the users' properties (managed directly from the directory).


To modify a user's properties, go to the **Administration** menu > **Users & Groups**. Search a user and click on the user's name to open his or her card. Edit it by modifying the fields in the modification form.

#### Changing a User's Password

Only administrators and power users can modify other users' password. However every user can modify his or her own password from his/her profile card.

!!! Tip
    When you use an external directory for users management, the **Change password** button is not displayed as you cannot edit your password.


To modify a user's password, go to the **Administration** menu > **Users & Groups** and click on the **Change Password** button.

<img src="../images/change-password-web-ui.png" alt="image" width="350">

#### Deleting a User

Only administrators and power users can delete users.

!!! Caution
    Deleting a user is a permanent action.


To delete a user, go to go to the **Administration** menu > **Users & Groups**. Search a user and click on the user's name to open his or her card. Click on **Delete** at the top-right hand corner and confirm.

### Managing Groups

Groups of users can be created and their properties modified directly in the Nuxeo Platform.

To make permissions management easier, you can create groups of users. Instead of giving (or denying) permissions to single users and repeat the same operations several times, you can give several users the same permission in one single manipulation by using a group.

Default groups are:

- **members**: Users in this group are the end-users users of the application.
- **power users**: Users in this group are the functional administrators of the application. They have a restricted access to the Admin tab, the administration user interface of the Nuxeo Platform, from which they can manage users and groups and edit the vocabularies.
- **administrators**: Users in this group are the technical administrators of the application. They have access to all the Admin tab features and are in charge of managing the application. Beside the functional administration features, they can edit the application configuration, install packages on the application, consult the application's statistics, restart the server, etc.

!!! Tip
    **Default groups:** Users must be in one of the groups "members" or "administrators" to be able to access content. Power users must be in both the "power users" and "members" groups.


Groups can be composed of users and of sub-groups. Sub-group's members automatically become members of the parent group. Thus, they are granted all the permissions you give to the group. You can create as many groups as needed.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Group name</td>
<td>The ID of the group. The ID cannot be modified.</td>
</tr>
<tr>
<td>Group label</td>
<td>The name of the group displayed to users.</td>
</tr>
<tr>
<td>Group&#x27;s members</td>
<td>Users that belong to the group.</td>
</tr>
</tbody>
</table>

#### Creating a Group

Only administrators and power users can create groups of users.

To create a group of users, go to **Administration** menu > **Users & Groups** > click on the **New** button and select Group from the drop down list. Fill in the creation form and save.

!!! Tip
    If you need to create several groups, check the box **Create another** next to the **Create** button. Your group is saved and the group creation form is displayed so you can immediately create another group.


#### Editing a Group

Only administrators and power users can modify groups.

Modifying groups most often consists in adding or removing members of the group. The name of the group cannot be changed.

<img src="../images/edit-group-web-ui.png" alt="image" width="350">

To edit a group, go to the **Administration** menu > **Users & Groups**. Search a group and click on its name to open its card. Click on the **Edit** tab, modify the group's members and click on the **Save** button. The users who are no longer members of the group are denied group's permissions. However they still have their individual permissions.

#### Deleting a Group

Only administrators and power users can delete groups.

To delete a group, go to **Administration** menu > **Users & Groups**. Search the group to delete and click on its name to open its card. Click on **Delete** and confirm.

## Vocabularies

Only administrators and power users can consult and manage vocabularies.

Vocabularies are the lists of labels used in the application, for instance in drop down lists. A vocabulary is composed of several entries, that are the options in the drop down lists. Some vocabularies are hierarchical, i.e. they have several levels. For instance, the **Subjects** metadata uses a two level vocabulary called `I10nsubjects`. First level is **Topic**. Second level is **Subtopic** and each entry is linked to a **Topic** entry.

Administrators and power users can only modify or delete vocabularies. They cannot create a new vocabulary from the user interface.

### Consulting Vocabularies

All vocabularies editable from the user interface are listed in the vocabularies management interface.

To consult a vocabulary or its entries click on the **Administration** menu > **Vocabularies** submenu and select the vocabulary you want to consult in the drop down list.

<img src="../images/vocabularies-web-ui.png" alt="image" width="600">

!!! Tip
    By default, the labels of default vocabularies entries are the IDs of labels in .properties files of source code.


### Vocabulary Entries Parameters

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>ID</td>
<td>Unique identifier for the vocabulary entry. The ID is not displayed to users.</td>
</tr>
<tr>
<td>Parent</td>
<td>This field is only displayed on hierarchical vocabularies second level. It indicates to which first level entry the current value is linked.</td>
</tr>
<tr>
<td>Label</td>
<td>Value of the entry that will be displayed to users on the application.</td>
</tr>
<tr>
<td>Obsolescence</td>
<td>Indicates if the entry should be displayed in the available values on edition.</td>
</tr>
<tr>
<td>Order</td>
<td>Indicates the rank of the entry in the vocabulary. Order is set at <code>10,000,000</code> by default.</td>
</tr>
</tbody>
</table>

### Adding a Vocabulary Entry

To add an entry to a vocabulary,click on the **Add Entry** button of the vocabulary, fill in the entry creation form and click on the **Save** button.

<img src="../images/new-entry-web-ui.png" alt="image" width="250">

The new entry is displayed in the list of the vocabulary entries. It is immediately available in the corresponding drop down list in the user interface.

### Editing a Vocabulary Entry

Editing a vocabulary entry can be changing its label, making it obsolete or changing its order. When you make an entry obsolete, it means that it will not be displayed in the available choices when you edit a document.

### Deleting a Vocabulary Entry

!!! Caution
    Deleting a vocabulary entry is a permanent action.


To delete vocabulary entry, click on the **Delete** button ![image](../images/delete_web-ui.png) of the entry to erase and confirm.The entry is permanently erased. The list of the vocabulary entries is displayed.

## Audit

The Audit view enables you to query the application audit and get reports on the activities and actions on the repository.

<img src="../images/admin-audit-view_web-ui.png" alt="image" width="600">

## Cloud Services

This section of the Admin tab enables administrators to manage the authentication with other applications using OAuth protocol.

<img src="../images/web-ui-cloud-services-tab.png" alt="image" width="600">

The **Services Providers** and **Services Providers Tokens** tabs enable to declare external applications to which the Nuxeo Platform will connect.

If you want to work with the [Nuxeo Live Connect](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-live-connect_index) addon, this is where you will need to set up your configuration.

## NXQL Search

[NXQL search](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_nxql_index) enables you to query the content of the platform using [Nuxeo query language](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_nxql_index), giving you access to as many criteria as you need.

<img src="../images/web-ui-nxql-search.png" alt="image" width="600">

For more information about NXQL search, read the [following documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nxql_index).
