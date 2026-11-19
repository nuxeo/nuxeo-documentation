---
"ft:title": "HOWTO: Customize the Info-View Pop-Up - JSF UI"
"ft:originId": "nuxeo_nxdoc_2023_how-to-customize-the-info-view-pop-up_index"
---
<!-- source: nxdoc\2023\how-to-customize-the-info-view-pop-up\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


The info-view pop-up displays the metadata of a selected document. You can customize it by Studio or an XML extension. The default info layout is used on the info view for documents that don't specify a specific info layout.

## Modifying the Info-View Pop-up by Default

Through Studio, the default info layout (the layout between the document title and the actions, on the right) can be easily customized.

1. In the **Listings & Views** item of the Studio tree, click on **Tabs** and click the **New** button.
2. On the creation form, fill in the Feature ID: `defaultInfoLayout`

    !!! Note
        Make sure to name your tab `defaultInfoLayout` to override the default one.


    On the Definition tab, a default grid with two columns is available by default.

3. Click on <!-- ![image](https://doc.nuxeo.com/assets/nxdoc/2023/simple-workflow-example/edit_wiz.png) --> and select **Remove** next to the default grid with the two columns.
4. Click on **Add Grid Row**, and select the row type that displays only one column.

    !!! Note
        If you use more than one column in the grid this will potentially break the style of the popup.


5. Drag and drop widgets from the right to the grid that you want to display on your info-view, The widget editor window pops up.

    !!! Tip
        You can put one widget or more by row to regroupe them and create a container with a title.


    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-customize-the-info-view-pop-up/default_info_layout.png" alt="image" width="450"> -->

6. In the **Activation** tab, on "Current document has one of the types" select **Nothing** to hide your custom tab from the content view,

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-customize-the-info-view-pop-up/info_view_activation.png" alt="image" width="450"> -->

7. Click on **Save** to save your modifications, both in the widget editor **and** in the main window. You can now deploy your changes on your platform.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-customize-the-info-view-pop-up/custom_info_view.png" alt="image" width="650"> -->

## Creating a New Info-View Pop-up for a given Document Type

You can customize the info layout for a document type by adding layouts to the `info` mode with a contribution on the UI type.

1. For example for a document type Contract, in Studio we create a tab named `InfoContract`,

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-customize-the-info-view-pop-up/info_contract.png" alt="image" width="450"> -->

2. Create an XML extension in the advanced settings to reference the tab layout. The generated layout is always of the form `FeatureID@tabLayout`.

```
<extension target="org.nuxeo.ecm.platform.types.TypeService" point="types">
  <type id="Contract">
    <layouts mode="info">
      <layout>InfoContract@tabLayout</layout>
    </layouts>
  </type>
</extension>
```

You should end up with something like this on your document type Contract:

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-customize-the-info-view-pop-up/contract_info_view.png" alt="image" width="650"> -->

**Related Documentation**

- [JSF and Ajax Tips and How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_jsf-and-ajax-tips-and-how-to-index_index)
- [Layout and Widgets (Forms, Listings, Grids)](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_layouts-and-widgets-forms-listings-grids_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)
