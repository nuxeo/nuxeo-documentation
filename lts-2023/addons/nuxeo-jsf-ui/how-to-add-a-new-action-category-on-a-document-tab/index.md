---
"ft:title": "HOWTO: Add a New Action Category on a Document Tab - JSF UI"
"ft:originId": "nuxeo_nxdoc_2023_how-to-add-a-new-action-category-on-a-document-tab_index"
---
<!-- source: nxdoc\2023\how-to-add-a-new-action-category-on-a-document-tab\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


Nuxeo Studio enables you to add new buttons and links, called actions, when you implement new features. These actions are located in predefined places on the page, that we call action categories.

It is possible to define new action categories on the custom tab of documents, that is to say new places on that tab where you can add new links, icons or buttons.

## Creating a New Category

**To create a new action category:**

1. In the **Settings** menu, click on **Registries** to unfold it, and click on the **Action categories** item.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-add-a-new-action-category-on-a-document-tab/registries_action_categories.png" alt="image" width="200"> -->

2. Click on **See Example** to display the example and click on the **Insert** link to use the example as a basis. The example is copied in the text area below.
3. Keep only the section `MyActionCat`.
4. Edit the `MyActionCat` definition:

    - replace `MyActionCat` by the ID of your new action category,
    - replace `My First Action Category` by the name of you new action category label that will be displayed in the Studio user interface. Be sure not to remove the double quotes.

5. Click on the **Save** button. You new category is now created. It is immediately available in the **Category** drop down list when you create or edit an action. But you haven't yet defined on which tab it should be available.

## Use Your New Category on the Custom Tab of a Document

To use your new category on a custom tab:

1. Create a new tab (**Listing & Views** > **Tabs**).
2. Define the structure of your tab, and, in the appropriate cell, drag and drop the **Toolbar actions** widget.
3. Click on the icon <!-- ![image](https://doc.nuxeo.com/assets/studio/2023/studio-icons-index/editor_area.gif) --> of the widget to edit it.
4. In the **Category** list, select your new category.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-add-a-new-action-category-on-a-document-tab/toolbar-action-widget-custom-category.png" alt="image" width="400"> -->

5. Click on the **Save** button. The new action location is saved and you can now create links and buttons to be displayed there.

**Popular How-Tos**

- [How to Add a Button in the JSF UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-add-a-button-in-the-jsf-ui_index)
- [How to Make the New Button Appear on a Custom Folderish Document](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-make-the-new-button-appear-on-a-custom-folderish-document_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)

**Related Documentation**

- [Custom Action Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_custom-action-types_index)
- [Standard Action Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_standard-action-types_index)
- [Tabs in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_tabs_index)
- [User actions categories](https://docs.hyland.com/access?ft:originId=nuxeo_studio_user-actions-categories_index)
