---
"ft:title": "Add predefined users and groups"
"ft:originId": "nuxeo_studio_add-predefined-users-and-groups_index"
---
<!-- source: studio\add-predefined-users-and-groups\index.html -->

Some features in Nuxeo Platform are restricted to very specific groups or users and will need to be configured through Nuxeo Studio. To make sure that users are not blocked by a missing group that the functional administrators would have forgotten to create, Studio enables you to configure users and groups that will automatically be created by the system. The "members" and "administrators" groups are groups created by the system and used for default permissions, for instance. This feature is also very useful when you want to prepare a demo and be sure that you just need to deploy your plugin to have everything ready.

The steps to add a new user or a new group are basically the same.

**To add a user or group:**

1. In the left menu, click **Roles and Permissions** and **Users & Groups**.

    1. If users and groups have already been created, The list of already existing users is displayed. Jump to step 3 to add new users.
    2. If users and groups haven't been defined yet, a **Create** button is displayed. Continue to step 2 to create default users and groups.

2. If no user and group have been defined, click on the **Create** button. The "Administrator" user and the groups "members" and "administrators" are automatically created by the system. You can now add new default users and groups.
3. In the Users or Groups tab, click the **Add** button.
4. In the window that pops up, type the new user's or group's name.

    <img src="../images/99afb88c-3d74-4719-beed-a4a26576f0ec.png" alt="Users and Groups" width="600">

5. Edit the user's or group properties (see below for more details).
6. Click **Save**.

    !!! Note
        When you deploy your customizations, you will need to empty your database to enable the creation of these users and groups. Until you do so, you will only have the users and groups of a default Nuxeo application.


    !!! Caution
        If you choose a Creation Table Policy of "Always", then at each reload or restart the Studio-defined users and groups will **completely replace** anything you may have changed from Nuxeo. Any updates, additions or removals done from Nuxeo will be lost.



**Users properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Name</td>
<td>Login of the user. It can only hold alphanumeric characters.</td>
</tr>
<tr>
<td>Password</td>
<td>Type the password of the predefined user.</td>
</tr>
<tr>
<td>First name</td>
<td>Optionally type the first name of the user.</td>
</tr>
<tr>
<td>Last name</td>
<td>Optionally type the last name of the user.</td>
</tr>
<tr>
<td>Email</td>
<td>Optionally type an email address for the user, that will be used for email alerts.</td>
</tr>
<tr>
<td>Company</td>
<td>Optionally fill in the user&#x27;s company name.</td>
</tr>
<tr>
<td>Groups</td>
<td>Use the <code>&gt;</code> and <code>&lt;</code> arrows to add or remove the user from one of the predefined groups.</td>
</tr>
</tbody>
</table>

**Groups properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Name</td>
<td>The name and ID of the group. It can only hold alphanumeric characters.</td>
</tr>
<tr>
<td>Description</td>
<td>An optional describing what the group is used for.</td>
</tr>
<tr>
<td>Users</td>
<td>Use the <code>&gt;</code> and <code>&lt;</code> arrows to add or remove predefined users from the group by default.</td>
</tr>
</tbody>
</table>

!!! Tip
    **User and Group prefix:** When filling a user or a group within a property, the prefix `user:` or `group:` should be set to avoid confusion since a group can have the same id as a user. Indeed, whenever a schema field can store a group or user id, this persisted id should be prefixed.
