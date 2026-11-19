---
"ft:title": "How to Grant the Edit Permission without the Remove Permission"
"ft:originId": "nuxeo_nxdoc_810_how-to-grant-the-edit-permission-without-the-remove-permission_index"
---
<!-- source: nxdoc\810\how-to-grant-the-edit-permission-without-the-remove-permission\index.html -->

As described on the page [Managing Permissions](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_810_managing-permissions_index), the Edit permission visible in the UI contains the permission to remove content. This means that you cannot grant the Edit permission and deny the Remove access right at the same level of the repository. So you need to override the [default `Write` permission](http://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewContribution/org.nuxeo.ecm.core.security.defaultPermissions--permissions) to be able to do that.

## Procedure

1. [Add a new contribution](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-contribute-to-an-extension_index) to remove the `Remove` permission from `Write` permission.

          <extension target="org.nuxeo.ecm.core.security.SecurityService"
            point="permissions">
            <permission name="Write">
              <remove>Remove</remove>
            </permission>
         </extension>

    This change will make the permission `ReadWrite`, displayed under the permission label "Edit" in the UI, act as wanted: it no longer includes the right to remove content.

    If you want users to be able to add and remove content, you must now grant them the Edit permission and the Remove permission. Or you can add a new permission that will behave like the default `ReadWrite` permission used to.

2. Define a new global permission to read, edit and remove content.

          <extension target="org.nuxeo.ecm.core.security.SecurityService"
            point="permissions">
           <permission name="ReadWriteAndRemove">
                <include>Read</include>
                <include>Write</include>
                <include>Remove</include>
            </permission>
          </extension>

3. Make the new `ReadWriteAndRemove` permission visible in the drop down list in the UI.

        <extension point="permissionsVisibility" target="org.nuxeo.ecm.core.security.SecurityService">
            <visibility>
              <item order="10" show="true">Read</item>
              <item denyPermission="Write" order="50" show="true">ReadWrite</item>
              <item denyPermission="Write" order="55" show="true">ReadWriteAndRemove</item>
              <item denyPermission="Remove" order="60" show="true">ReadRemove</item>
              <item order="100" show="true">Everything</item>
            </visibility>
          </extension>

    <img src="../images/ReadWriteAndRemove_permission_UI.png" alt="image" width="400">

4. Add the new permission label to [your internationalization files](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-upload-labels-translations-in-nuxeo-studio-i18n_index).
5. [Deploy your customizations](https://docs.hyland.com/access?ft:originId=nuxeo_studio_deploying-your-project-in-dev-mode_index).

**Related Documentation**

- [Managing Permissions](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_810_managing-permissions_index)
- [How to Upload Labels Translations in Nuxeo Studio (i18n)](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-upload-labels-translations-in-nuxeo-studio-i18n_index)
- [How to Contribute to an Extension](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-contribute-to-an-extension_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-index_index)
