---
"ft:title": "Add a new Permission in the UI"
"ft:originId": "nuxeo_studio_add-a-new-permission-in-the-ui_index"
---
<!-- source: studio\add-a-new-permission-in-the-ui\index.html -->

This howto gives you the steps to add a new permission in the permissions list of Nuxeo applications. For instance, in the Permissions tab in Nuxeo Platform. You can then leverage this permission in the [definition of new user actions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-add-a-button-in-the-jsf-ui_index) to filter who should see the new button, link or icon or in [automation chains](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-create-an-automation-chain_index).

To create a new permission in Nuxeo:

1. Unfold the **Roles and Permissions** menu entry and click on **Permissions**.
2. Click on the **New** button.
3. On the window that pops up give your new permission a Feature ID and click on the **OK** button.
4. Select where the permission should be displayed in the drop down menu and click on **Add**.

    <img src="../images/f7373240-d011-4520-a52b-231d56f4ae3b.png" alt="Create New Permission" width="650">

5. When you have chosen all the places where the permission should be displayed, click **Save** to save your modifications.
6. Don't forget to translate the permission label [using an I18N translation file](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-upload-labels-translations-in-nuxeo-studio-i18n_index) if needed.

!!! Tip
    After you updated your Nuxeo application with Studio customizations, you must restart your server so the new permission is displayed.


**Related documentation**

- Implement the News "Publishing" Process
