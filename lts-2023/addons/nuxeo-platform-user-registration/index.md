---
"ft:title": "Nuxeo Platform User Registration"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2023"
"ft:locale": "en-US"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-platform-user-registration_index"
---
<!-- source: nxdoc\2023\nuxeo-platform-user-registration\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


The [Nuxeo Platform User Registration addon](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-platform-user-registration) enables users to invite external users to access a specific space of the Platform or a limited set of spaces. The invitations must be approved by an administrator of the Platform.

## Installation

This addon requires no specific installation steps. It can be installed like any other package with [nuxeoctl command line](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_installing-a-new-package-on-your-instance_index) or [from the Marketplace](https://connect.nuxeo.com/nuxeo/site/marketplace).

When you have installed the package, as an admin, you have three new sub tabs under the **Manage** tab of any folderish document:

- User Invitation
- Bulk Invitation
- User Registration Requests

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-platform-user-registration/manage-tab-user-registration.png" alt="image" width="450"> -->

You also have a new **User Registration** tab in the **Admin** tab.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-platform-user-registration/user_registration_admin_tab.png" alt="image" width="600"> -->

## Configuration

### Setting Up Email Sending

The Nuxeo Platform User Registration addon sends email to the invited user with his credentials. So your Nuxeo server must be able to reach an e-mail server. This is the same configuration that the one required for the email alerts to work. See [how to enable e-mail alerts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_set-up-email-notification_index).

### Global Configuration

The administrators can set up some configuration directly from the **Admin** > **User registration** > **Configuration** tab.

Possible configuration options are:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Allow New User Creation</td>
<td>Enables users to invite user that don&#x27;t have an account on the Platform. A new user account is then created. The new user is not included in any group by default.</td>
</tr>
<tr>
<td>Force Rights Assignment</td>
<td>This option is useful when user is manually created at a later time or comes from a computed group.</td>
</tr>
<tr>
<td>Direct Validation If User Exists</td>
<td>If a user invites a user that has already been invited to another space and so who already has a account on the Platform, then the administrators don&#x27;t have to approve the invitation again. It is directly approved by the system.</td>
</tr>
<tr>
<td>Local Registration Tab</td>
<td>Displays a User registration requests subtab in the local <strong>Manage</strong> tab of a space, that displays the invitations that were done from the current space and their status.</td>
</tr>
</tbody>
</table>

## Functional Overview

The user registration process takes three steps:

1. A user with Manage everything right invite one or several persons to access a workspace (or another type of space).
2. The administrators of the application review this invitation and approve or reject it.
3. If the invitation has been approved by the administrators, an email is sent the invited user(s) so he validates his invitation. If the invitation has been rejected, it is canceled.

### Inviting Users

#### Inviting a Single User to the Platform

Users with Manage rights on workspaces or section can invite users to the Platform.

To invite a user:

1. Click on the **User invitation** sub tab.
2. Fill in the form (see below for details).

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-platform-user-registration/manage-tab-user-registration.png" alt="image" width="450"> -->

3. Click on the **Invite user** button. The administrators now have to approve the invitation so the invited user receives an invitation by email.

**Invitation form details**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Email</td>
<td>The email address to which the invitation will be sent.</td>
</tr>
<tr>
<td>User name</td>
<td>The username the invited user will use to log in.</td>
</tr>
<tr>
<td>First name</td>
<td>The invited user&#x27;s first name.</td>
</tr>
<tr>
<td>Last name</td>
<td>The invited user&#x27;s last name.</td>
</tr>
<tr>
<td>Permission</td>
<td>The access right you want to give the invited user on the space.</td>
</tr>
<tr>
<td>Time Frame</td>
<td>Period during which the access right given to the user will be valid.</td>
</tr>
<tr>
<td>Groups</td>
<td>The group(s) in which the user will be a member.</td>
</tr>
<tr>
<td>Comment</td>
<td>A comment for the invited user to explain why he&#x27;s invited, for instance. This comment will be in the invitation email.</td>
</tr>
<tr>
<td>Send me a copy</td>
<td>Your email address will be in the Cc recipients of the invitation email.</td>
</tr>
</tbody>
</table>

#### Inviting Several Users

It is possible to invite several users at the same time. You just need to provide their email addresses and indicate what permission they will have on the space. After the administrator has approved the invitations, the invited users receive an email to validate their invitation.

To invite several users at the same time to a space:

1. Click on the **Bulk Invitation** sub tab.
2. Fill in the form (see below).
3. Click on the **Invite List** button. The administrators now have to approve the invitations so the invited users receive an invitation by email.

**Bulk Invitation Form Details**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Fields</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>List of Recipients</td>
<td>The email addresses of the users you want to invite to the space. The email address will be their login. Use a comma (<code>,</code>) to separate the emails.</td>
</tr>
<tr>
<td>Permission</td>
<td>The access right you want to give the invited users on the space.</td>
</tr>
<tr>
<td>Comment</td>
<td>A comment for the invited user to explain why he&#x27;s invited, for instance. This comment will be in the invitation emails.</td>
</tr>
<tr>
<td>Send me a copy</td>
<td>Your email address will be in the Cc recipients of the invitation emails.</td>
</tr>
</tbody>
</table>

### Managing Pending Invitations

When users invite external people to access the Platform, a new user account is created for this new external user. This is why the invitation must be approved by an administrator before the invitation is actually sent.

Invitations can have different statuses:

- Created: A local manager invited a user; administrator now have to approve or reject the invitation and the required user account creation.
- Approved: An administrator has approved the invitation; the needed user account is created and an invitation email is sent to the user.
- Rejected: An administrator has refused the invitation and the creation of the required new user account.
- Accepted: The invited user has confirmed he received the invitation by clicking on the validation link in the invitation email.

#### Approving an Invitation

To approve an invitation:

1. Click on the sub tab **User Registration Requests** of the space. You can also see all invitation requests from the **Admin** > **User Registration Requests** tab.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-platform-user-registration/review-user-invitation.png" alt="image" width="600"> -->

2. Click on the **Approve** button next to the invitation.<br> Now that the invitation has the state Approved, you can:

    - Click on **Revive**: It will resend a new mail to the user to remember him he has been invited.
    - Click on **Delete**: It will cancel the creation of the account if the user hasn't already accepted the invitation by entering his password.
    - Click on **Validate**: It will finalize the invitation process.

        <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-platform-user-registration/accepted-user-registration.png" alt="image" width="600"> -->


#### Rejecting an Invitation

To reject an invitation:

1. Click on the sub tab **User registration Requests** of the space. You can also see all invitation requests from the **Admin** > **User Registration** tab.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-platform-user-registration/review-user-invitation.png" alt="image" width="600"> -->

2. Click on the **Reject** link of the invitation to validate. The invitation now has the state Rejected.

### Validating Your Invitation

When you have been invited to a workspace, a folder or any type of space in the Nuxeo Platform, you get an email with a link to validate your invitation.

1. Click on that link to validate your invitation.
2. Create your password by typing it.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/managing-users-and-groups/invitation-password-creation.png" alt="image" width="300"> -->

3. Log in to the Nuxeo Platform.

Once the invited user has validated the invitation by clicking on the invitation link and setting his password, the administrator can see the invitation in **Accepted** state.

## Technical Configuration Overview

The user registration contributes to the `nuxeo-invite` and `nuxeo-webengine-invite` modules.

### Default Configuration of the User Registration

```
<extension target="org.nuxeo.ecm.user.registration.UserRegistrationService"
             point="configuration">
    <configuration merge="true">
      <requestDocType>UserRegistration</requestDocType>
      <container>
        <docType>UserRegistrationContainer</docType>
        <parentPath>/management/</parentPath>
        <name>registrationRequests</name>
        <title>Registration Requests Container</title>
      </container>
        <userInfo>
          <schemaName>userinfo</schemaName>
          <usernameField>userinfo:login</usernameField>
          <passwordField>userinfo:password</passwordField>
          <emailField>userinfo:email</emailField>
          <firstnameField>userinfo:firstName</firstnameField>
          <lastnameField>userinfo:lastName</lastnameField>
          <groupsField>userinfo:groups</groupsField>
          <companyField>userinfo:company</companyField>
        </userInfo>
      <validationEmail>
        <title>You are invited to access Nuxeo</title>
        <template>skin/views/userRegistration/EmailInviteDocTemplate.ftl</template>
      </validationEmail>
      <reviveEmail>
        <title>You are invited to access Nuxeo</title>
        <template>skin/views/userRegistration/ReviveEmailInviteDocTemplate.ftl</template>
      </reviveEmail>
      <enterPasswordUrl>site/userRegistration/enterpassword/</enterPasswordUrl>
      <validationRelUrl>site/userRegistration/validate</validationRelUrl>
      <registrationUserFactory>org.nuxeo.ecm.user.registration.DefaultRegistrationUserFactory</registrationUserFactory>
    </configuration>
  </extension>
```

You can contribute to the default user registration configuration or add your new configuration by adding a specific `name` attribute in the `configuration` tag.

!!! Tip
    The invitation UI action uses the `default_registration` name to get the configuration of the user registration. If you contribute a new configuration name you will have also to contribute new actions that will use this configuration.


Each user invitation request is actually a document stored in a specific container. In the default configuration, requests are stored under `/management` .

- The container type is `UserRegistrationContainer`. The folder is created if it does not exist. It has the facet `RegistrationConfiguration` to store the configuration name of the request object.
- The user registration request documents have the type `UserRegistration` that store all request metadata (username, email etc) thanks to the `UserInvitation` facet.

## How to Contribute a New "User Registration Request" Document Type

See the page [How to Contribute a New "User Registration Request" Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-contribute-a-new-user-registration-request-document-type_index).

**Related Documentation**

- [Authentication and User Management](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_authentication-and-user-management_index) (developer documentation)
- [How to Contribute a New "User Registration Request" Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-contribute-a-new-user-registration-request-document-type_index)
- [Managing Users and Groups](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_administration_index) (user documentation)
- [Setup Best Practices](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_setup-best-practices_index) (admin documentation)
