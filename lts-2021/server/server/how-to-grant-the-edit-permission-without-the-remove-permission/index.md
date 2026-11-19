---
"ft:title": "HOWTO: Grant the Edit Permission without the Remove Permission"
"ft:originId": "nuxeo_nxdoc_2021_how-to-grant-the-edit-permission-without-the-remove-permission_index"
---
<!-- source: nxdoc\2021\how-to-grant-the-edit-permission-without-the-remove-permission\index.html -->

As described on the page [Managing Permissions](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2021_permissions_index), the **Edit** permission, visible in the UI, contains the permission to remove content (`Remove`).<br> It means that you cannot grant the **Edit** permission (`Write`) without the `Remove` permission at the same time.

So if you want to be able to grand the **Edit** permission without the `Remove` one, you need to override the [default `ReadWrite` permission](https://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewContribution/org.nuxeo.ecm.core.security.defaultPermissions--permissions).

We will do that in two steps:

- First, override the default **Edit** permission to remove the `Remove` permission.
- Then, create a new permission `ReadWriteAndRemove` (equivalent to the default **Edit** permission overridden above).

## Override the Edit Permission

1. [Add a new contribution](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-contribute-to-an-extension_index) to remove the `Remove` permission from `Write` permission.<br> Check the [Nuxeo Explorer](https://explorer.nuxeo.com/nuxeo/site/distribution/Nuxeo%20Platform%20LTS%202019-10.10/viewExtensionPoint/org.nuxeo.ecm.core.security.SecurityService--permissions) page to update the suitable extension point.

        <extension target="org.nuxeo.ecm.core.security.SecurityService"
        point="permissions">
        <permission name="Write">
          <remove>Remove</remove>
        </permission>
        </extension>


This change will make the permission `ReadWrite`, displayed under the permission label **Edit** in the UI, act as wanted: it no longer includes the right to remove content.

## Create a New Permission

If you want users to be able to add and remove content, you must now grant them the `Write` permission and `Remove` permission. Or you can add a new permission that will behave like the default `ReadWrite` permission used to.

1. Define a new global permission to read, edit and remove content.

          <extension target="org.nuxeo.ecm.core.security.SecurityService"
            point="permissions">
           <permission name="ReadWriteAndRemove">
                <include>Read</include>
                <include>Write</include>
                <include>Remove</include>
            </permission>
          </extension>

2. Make the new `ReadWriteAndRemove` permission visible in the drop down list in the UI. <br> Check the [Nuxeo Explorer](https://explorer.nuxeo.com/nuxeo/site/distribution/10.10/viewExtensionPoint/org.nuxeo.ecm.core.security.SecurityService--permissionsVisibility) page to see how to register permission visibility in user interface.

        <extension point="permissionsVisibility" target="org.nuxeo.ecm.core.security.SecurityService">
            <visibility>
              <item order="10" show="true">Read</item>
              <item denyPermission="Write" order="50" show="true">ReadWrite</item>
              <item denyPermission="Write" order="55" show="true">ReadWriteAndRemove</item>
              <item denyPermission="Remove" order="60" show="true">ReadRemove</item>
              <item order="100" show="true">Everything</item>
            </visibility>
          </extension>

3. [Deploy your customizations](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-dev-tools-extension_index).

<img src="../images/5648e7f2-0ccf-4680-af6b-f4ba352ec9e3.png" alt="readwriteandremove-permission-ui.png" width="350">

**Related Documentation**

- [Managing Permissions](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2021_permissions_index)
- [HOWTO: Upload Labels Translations in Nuxeo Studio (i18n)](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-upload-labels-translations-in-nuxeo-studio-i18n_index)
- [HOWTO: Contribute to an Extension](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-contribute-to-an-extension_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-index_index)
