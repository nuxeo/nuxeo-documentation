---
"ft:title": "Account Management"
"ft:originId": "nuxeo_studio_account-management_index"
---
<!-- source: studio\account-management\index.html -->

## Users Tab

<img src="../images/users-tab-account-management.png" alt="image" width="600">

### Adding Users

To add a new user, click the **Add User** button and fill in the email address, first name, last name, and optionally tags.

<img src="../images/users-tab-add-user.png" alt="image" width="600">

You can add existing tags or create new ones (by clicking **Create item** under tags field). Click **Done** to save the user.

If there is no NOS account associated with provided email, email with link to set it up will be sent automatically. The setup link is valid for 7 days, after which our support team can send a new email upon request.

### Managing Tags

By clicking the **Manage Tags** button you will open a pop-up window in which you can see the list of tags used in the organization and the number of their users.

<img src="../images/users-tab-manage-tags-1.png" alt="image" width="600">

To add a new tag, enter its name into the search box and click **Create item**.

<img src="../images/users-tab-manage-tags-2.png" alt="image" width="600">

You can edit existing tags by clicking the pencil icon next to a tag’s name, editing the entry and clicking the checkmark icon.

<img src="../images/users-tab-manage-tags-3.png" alt="image" width="600">

To delete an existing tag, click the trash icon next to it and click **Confirm** in the pop-up window.

### Searching Users

Use the search box to find users by user ID, full name, or email.

<img src="../images/users-tab-search-users.png" alt="image" width="600">

### Filtering Users

Filter the user list by tag using the **Filter by tag** bar.

<img src="../images/users-tab-filter-users.png" alt="image" width="600">

### User View Page

Click a user's entry to access the user view page. Here, you can see:

- Their full name
- Their Okta user profile with a link
- Tags assigned to them
- Groups they belong to
- Linked services

<img src="../images/users-tab-user-view-page.png" alt="image" width="600">

You can navigate to the group view page by clicking an entry in the **Groups** table on the bottom and to the service view page by clicking an entry in the **Services** table.

#### Editing User Information

On the user view page, click the **Edit** button to modify the user's email, first name, last name, and tags.

<img src="../images/users-tab-user-view-page-edit.png" alt="image" width="600">

#### Removing Users

You can remove a user from the organization using the **Remove** button in the user view page. Confirming the action will remove access to all applications and services from this organization; it does not delete the user account. If that user is also a member of other organizations, access to them remains unchanged.

<img src="../images/users-tab-user-view-page-remove.png" alt="image" width="600">

#### Group and Service Management

By using the search box in the user view page, you can search for groups the user is part of and services the user is associated with. By clicking the **Manage Groups** button you can assign the user to groups or take back group assignment.

<img src="../images/users-tab-user-view-page-manage-groups.png" alt="image" width="600">

By clicking on a group’s name in the **Manage Groups** pop-up window, you switch the position of it (Unassigned or Assigned).

<img src="../images/users-tab-user-view-page-manage-groups-popup.png" alt="image" width="600">

Click **Confirm** to save changes.

You can also manage services the user is assigned to by clicking the **Manage Services** button.

<img src="../images/users-tab-user-view-page-manage-services.png" alt="image" width="600">

By clicking on a service’s name in the **Manage Services** pop-up window, you switch the position of it (Unassigned or Assigned). Click **Confirm** to save changes, like in Groups management pop-up.

## Groups Tab

In the **Groups** tab you can see a list of all groups in your organization, with their name, number of members and description.

<img src="../images/groups-tab.png" alt="image" width="600">

### Searching Groups

Utilize the search box to search the list of groups using their names.

<img src="../images/groups-tab-search.png" alt="image" width="600">

### Creating Custom Groups

Create new custom groups by clicking the **Create Group** button,

<img src="../images/groups-tab-create-group-1.png" alt="image" width="600">

filling in the name and description fields and confirming group creation in the pop-up window.

<img src="../images/groups-tab-create-group-2.png" alt="image" width="600">

Once a group is created, you can assign users to it by clicking on their names in the pop-up window.

<img src="../images/groups-tab-create-group-3.png" alt="image" width="600">

You can also add users to groups from the group view page.

### Editing Groups

You can edit a group’s description by clicking the pencil icon on the list, inserting a new group description and confirming changes in the pop-up window.

<img src="../images/groups-tab-edit.png" alt="image" width="600">

### Deleting Groups

You can delete a group by clicking the trash icon and confirming your choice in the pop-up window.

<img src="../images/groups-tab-delete.png" alt="image" width="600">

### Group View

Clicking on a group's name in the table will take you to the group view, where you can see a list of members and services associated with that group.

<img src="../images/groups-tab-group-view.png" alt="image" width="600">

#### Searching Assigned Users

You can use the search box to find members of the given group by their name.

<img src="../images/groups-tab-group-view-search.png" alt="image" width="600">

You can go to the user view page by clicking an entry in the **Members** table, and to the service view page by clicking an entry in the **Services** table.

#### Managing Group Members

By clicking the **Manage Members** button you can edit the list of users assigned to this group.

<img src="../images/groups-tab-group-view-members-1.png" alt="image" width="600">

By clicking a user’s name in the **Manage Members** pop-up window, you switch the position of them (Unassigned or Assigned). Click **Update** to save changes.

<img src="../images/groups-tab-group-view-members-2.png" alt="image" width="600">

#### Managing Group Services

You can also manage services the group is assigned to by clicking the **Manage Services** button.

<img src="../images/groups-tab-group-view-services-1.png" alt="image" width="600">

By clicking a service’s name in the **Manage Services** pop-up window, you switch the position of it (Unassigned or Assigned). Click **Update** to save changes.

<img src="../images/groups-tab-group-view-services-2.png" alt="image" width="600">

## Services Tab

The **Services** tab lists all organization-linked services, categorized into four types. Information displayed includes start and end dates, associated projects, available seats, and service validity.

<img src="../images/services-tab.png" alt="image" width="600">

### Permissions

Only Admin Users and Power Users can create, edit, and delete services. OrgAdmins can request a service via the **Request Service** button to create a Jira ticket.

### Creating Services

Click the **Request Service** button to request a new service.

<img src="../images/services-tab-request-service-1.png" alt="image" width="600">

In the pop-up window, specify the type of service and its name, set the start and end dates and add a description if necessary. Click **Request** button to save the changes.

<img src="../images/services-tab-request-service-2.png" alt="image" width="600">

### Updating and Deleting a Service

By clicking the pencil icon in the table, you can update information about a given service: its name, start date and end date.

<img src="../images/services-tab-edit-service-1.png" alt="image" width="600">

Click **Update** button to save the changes.

<img src="../images/services-tab-edit-service-2.png" alt="image" width="600">

By clicking the trash icon, you can delete a service from your organization.

### Service View

By clicking an entry in the table of services, you will go to the service view, where you can see all members and projects associated with that service. You can use the search box to find members and projects by their name.

<img src="../images/services-tab-service-view.png" alt="image" width="600">

#### Searching Assigned Users And Projects

You can use the search box to find users and projects that can access this service.

<img src="../images/services-tab-search.png" alt="image" width="600">

#### Managing Service Members and Projects

By clicking the **Manage Members** button you can edit the list of users assigned to this service.

<img src="../images/services-tab-service-view-magnage-members-1.png" alt="image" width="600">

By clicking a user’s name in the **Manage Members** pop-up window, you switch the position of them (Unassigned or Assigned). Click **Update** button to save changes.

<img src="../images/services-tab-service-view-magnage-members-2.png" alt="image" width="600">

You can also manage projects assigned to the service by clicking the **Manage Projects** button.

<img src="../images/services-tab-service-view-manage-projects-1.png" alt="image" width="600">

By clicking a service’s name in the **Manage Services** pop-up window, you switch the position of it (Unassigned or Assigned). Click **Update** button to save changes.

<img src="../images/services-tab-service-view-manage-projects-2.png" alt="image" width="600">
