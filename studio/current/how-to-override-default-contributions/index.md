---
"ft:title": "HOWTO: Override Existing Contributions"
"ft:originId": "nuxeo_studio_how-to-override-default-contributions_index"
---
<!-- source: studio\how-to-override-default-contributions\index.html -->

This tutorial provides steps to override Web UI Default contributions with Nuxeo Studio.

Learn how to customize the User Settings Menu by:

- Restricting access to a contribution in a menu to a specific group of users
- Copying a contribution from the Administration menu in the User Settings menu
- Configuring the order of contributions in a menu

<img src="../images/f2b96a32-5333-4a95-a656-cce6b7cca97d.png" alt="User settings menu" width="250">

## Restricting Access to a Specific Group

In this section, we will restrict access to the authorized apps menu only to Administrators.

<img src="../images/0b23b253-2c55-4ce2-9c29-53d709743864.png" alt="Edit contribution " width="600">

1. In **Studio Designer**, go to **Drawer** > **Main Menu Pages**.
2. Hover over **authorizedAppsUserPage** and click **Edit**.
3. In Activation Filter section, click **DEFINE FILTERS**.
4. In User has membership of, enter **administrators**.
5. Save.

## Copying a Contribution

In this section, we want to give access to a contribution that is by default available in the Administration menu, the Analytics page in the **User Settings** menu.

<img src="../images/2dd8c1ad-aa51-4319-a6b7-8853c4ac1db9.png" alt="Copy contribution analytics" width="600">

1. In **Studio Designer**, go to **Drawer** > **Main Menu Pages**.
2. Hover over **adminAnalyticsPage** and click **Copy**.
3. In **Identity** > **Name**, edit the name to `userAnalyticsPage`.
4. In User will access it from, select **User Menu**.
5. In Activation Filter, click **DEFINE FILTERS**.
6. In Custom expression, remove `user.isAdministrator` to enable this contribution to be displayed to all users.
7. Save.

<img src="../images/ed9ce51f-c702-44ca-9178-46ad4878df3c.png" alt="Configuration userAnalyticsPage" width="600">

## Disabling a Contribution

In this section, we will disable the Theme page so that the user cannot select another theme than the default one.

<img src="../images/57bb0b91-c249-4562-bb4b-0aa4073cb834.png" alt="Disable contribution themes" width="600">

1. In **Studio Designer**, go to **Drawer** > **Main Menu Pages**.
2. Hover over **themesUserMenuItem** and click on the toggle button.
3. Save.

## Configuring the Order of Contributions

In this section, we will reorder the contributions of the User Settings menu to showcase the pages we just configured.

1. In **Studio Designer**, go to **Drawer** > **Main Menu Pages**.
2. Hover over **userAnalyticsPage** and click **Edit**.
3. In Order, enter `3`.
4. Save your changes and return to Main Menu Pages.
5. Hover over **authorizedAppsUserPage** and click **Edit**.
6. In Order, enter `4`.
7. Save and deploy to your instance.

You should have this result.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>For administrator users</th>
<th>For non-admistrator users</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/f73344cd-a726-4378-9832-bebbd5cba976.png" alt="Customized menu " width="300"></td>
<td><img src="../images/500b4e0c-bdea-4bfb-bb9b-fc15c0a6d2a9.png" alt="Customized menu members" width="300"></td>
</tr>
</tbody>
</table>
