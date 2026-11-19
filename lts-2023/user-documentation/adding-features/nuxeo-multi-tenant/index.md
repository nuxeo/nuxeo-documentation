---
"ft:title": "Nuxeo Multi-Tenant"
"ft:originId": "nuxeo_userdoc_2023_nuxeo-multi-tenant_index"
---
<!-- source: userdoc\2023\nuxeo-multi-tenant\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


[Nuxeo Multi-tenant](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-multi-tenant) enables to have [domains](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-platform-concepts_index), or tenants, that are independent from each other, with their own users, vocabulary values etc.

It is possible to have several domains on the default Nuxeo Platform without using Nuxeo Multi-tenant, but they all share the same [vocabularies definition](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_managing-vocabularies_index) and users. This means that when users [configure the access to a workspace](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_managing-permissions_index), for instance, and search for users, they can see all the users of the application. Nuxeo Multi-tenant modifies this behavior and enables domains to be completely isolated from each other, including their users and vocabulary values. The tenant structure is the same as the default domain on a default Nuxeo Platform application.

## Isolated Items

Once tenant isolation is activated (see below), the following items are isolated and can only be seen from their tenant:

- Users
- Groups
- Vocabularies (I10subjects and I10coverage)
- Search forms
- Documents

<img src="https://www.lucidchart.com/publicSegments/view/54e34139-0790-4e01-92ed-614a0a00cdf0/image.png" alt="image" width="500">

## Global Administrator vs Tenant Administrator

The multi-tenant addon adds the notion of global administrator and tenant administrator to the Nuxeo Platform.

Global administrators are technical administrators in charge of the configuration of the whole application through the Admin tab. The Administrator default user is a global administrator. For instance, they can install updates and new modules to the Platform, restart the server, configure the Platform so it can be accessible from other applications, etc.

Tenant administrators are functional administrators who have access to a "light" version of the Admin tab. They are the powerusers of the tenant. From there, they can create and edit users and group, and modify vocabularies. Their changes are applied to their tenant only, instead of the whole application.

## Activating Multi-Tenancy

Multi-tenancy is not automatically available on your Nuxeo Platform after the [package has been installed](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-multi-tenant_index). You need to activate it.

To activate multi-tenancy:

1. In the Admin tab, click on the **Tenant isolation** tab.
2. Click on the **Enable** button. Tenant isolation status goes to "enabled". You can now create new tenants.

## Creating a New Tenant

Only global administrators can create new tenants.

When a global administrator creates a new tenant, he needs to define some elements of local configuration.

**To create a new tenant:**

1. On the page "Domains of the default server", click on **Create a new domain**.
2. Fill in the creation form.

    - Give the tenant a title and optionally a description.
    - Select the presentation of content lists in the domain.
    - Select which document types should be available or not in the tenant.
    - Select the search forms that should be used in the tenant.

        <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/nuxeo-multi-tenant/multi-tenant-creation-form.png" alt="image" width="350"> -->

3. Click on **Create**.<br> The **Content** tab of the new tenant is displayed.<br> The tenant is accessible by administrators only. You now need to define who the tenant administrator(s) is or are.

## Defining the Tenant Administrator

Tenant administrators can create new users and manage access to the tenant. They can also edit vocabularies to customize the metadata values.

When the tenant is just created, the global administrator should define at least one tenant administrator, who will then be able to delegate permissions and possibly define other tenant administrators.

It takes two steps to make a user a tenant administrator.

**Step 1: Edit the user's properties to associate them with a tenant:**

1. Click on the **Admin** main tab, and then on the **Users & groups** tab.<br> The members management interface opens on the user directory search form.
2. Search a user and click on the user's name to open their card.<br> The user's card is displayed.
3. Click on the **Edit** tab.
4. In the **Tenant ID** list, select the domain you want the user to be an administrator of.

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/nuxeo-multi-tenant/multi-tenant-user-card.png" alt="image" width="350"> -->

5. Click on the **Save** button.<br> The **View** tab is displayed with your modifications.<br> The user now has access to the tenant. You now need to declare them as an administrator of the tenant.

**Step 2: Declare the user as a tenant administrator:**

1. On the domain root, click on the **Manage** tab.
2. In the first tab **Tenant isolation**, type the username, first name or last name of the user you want to be an administrator. The names of the users corresponding to the typed characters are automatically displayed as you type.

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/nuxeo-multi-tenant/multi-tenant-admin-search.png" alt="image" width="350"> -->

3. Click on the user you want to give permissions to.
4. Click on **Save**. The user now has access to the tenant administration and to the **Users and groups** and **Vocabularies** tabs of the Admin main tab.

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/nuxeo-multi-tenant/multi-tenant-admin-center.png" alt="image" width="450"> -->

    The user is automatically added in two virtual groups: a **powerusers** group for functional administration and a tenant administrators group for administration features.

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/nuxeo-multi-tenant/multi-tenant-user-groups.png" alt="image" width="350"> -->


## Giving Access to the Tenant

On a default installation of the Nuxeo Platform, permissions are configured so members have read access to the content. This behavior can be modified by changing the permissions.

Users created by the tenant administrators automatically have "Read" access to the tenant. Indeed, they are automatically members of a virtual group that has "Read" right on the tenant. They don't need to be part of the default "members" group, being a member of the tenant is enough to access content.

Tenant administrators can then [delegate permissions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_managing-permissions_index) in the tenant, which will define what the user can do in the tenant.

## Defining the Tenant Specific Vocabulary Values

The vocabularies I10subjects and I10coverage are isolated and don't display any value by default once you activated tenant isolation. Tenant administrators should edit the vocabularies to customize the metadata values displayed to the tenant users.

See the [Managing Vocabularies](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_managing-vocabularies_index) page.

**Related user documentation**

- [Managing Users and Groups](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_managing-users-and-groups_index)
- [Managing Permissions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_managing-permissions_index)
- [Managing Vocabularies](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_managing-vocabularies_index)
- [Local Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_local-configuration_index)
