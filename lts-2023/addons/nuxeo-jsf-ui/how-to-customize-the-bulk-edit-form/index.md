---
"ft:title": "HOWTO: Customize the Bulk Edit Form - JSF UI"
"ft:originId": "nuxeo_nxdoc_2023_how-to-customize-the-bulk-edit-form_index"
---
<!-- source: nxdoc\2023\how-to-customize-the-bulk-edit-form\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


The bulk edit screen offers a form that allows to edit several documents at the same time. This is implemented using the [BulkEditService](http://explorer.nuxeo.org/nuxeo/site/distribution/latest/viewComponent/org.nuxeo.ecm.webapp.bulkedit.BulkEditService) component. You can customize it with Studio by creating a form layout named `bulkEdit`. The "Edit" layout will be used on the bulk edit popup. The default bulk edit layout can be found on [GitHub](https://github.com/nuxeo/nuxeo/blob/master/nuxeo-dm/nuxeo-platform-webapp-core/src/main/resources/OSGI-INF/layouts-contrib.xml) or in the [Explorer](http://explorer.nuxeo.org/nuxeo/site/distribution/latest/viewContribution/org.nuxeo.ecm.platform.forms.layouts.webapp--layouts).

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-customize-the-bulk-edit-form/default_bulk_edit.png" alt="image" width="350"> -->

## Creating a Form Layout in Studio

1. In Studio, go to **Listings & Views** > **Form Layouts** and click on **New**.
2. Fill in the Feature ID: `bulkEdit` and click on **Next**.

    !!! Tip
        Make sure that your form layout is named `bulkEdit` to override the default one.


3. Go to the **Edit Layout** tab.
4. Drag and drop the widgets you need.
5. In the Advanced Configuration part, attach the `layout_bulkedit_template.xhtml` which is in the folder `$NUXEO/nxserver/nuxeo.war/layouts`.

    !!! Tip
        See the GitHub documentation about the [layout bulk edit template](https://github.com/nuxeo/nuxeo/blob/master/nuxeo-jsf/nuxeo-platform-webapp-base/src/main/resources/web/nuxeo.war/layouts/layout_bulkedit_template.xhtml).


6. Click on **Save**.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-customize-the-bulk-edit-form/edit_layout_bulk_edit.png" alt="image" width="600"> -->

### Deploying Changes on Your Nuxeo Platform Instance

1. Go to your Nuxeo Platform instance.
2. Connect as Administrator with Administrator password.
3. Click on **Admin Center** > **Update Center** > **Nuxeo Studio**.
4. Click on the **Update** button.
5. Go to a workspace and edit your documents.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-customize-the-bulk-edit-form/custom_bulk_edit_2.png" alt="image" width="350"> -->

## Specific Cases

When you want to create a bulk edit form with the possibility to edit the collections and the tags, you need a particular configuration.

**Tags**

When you configure a widget to select tags, the field that needs to be referenced is `contextData['request/bulk_tags']`

1. Drag and drop a generic widget from the right to the grid.
2. Fill in the creation form.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-customize-the-bulk-edit-form/tags_widget_editor.png" alt="image" width="350"> -->

3. In the Edit Properties, select **Yes** for the **Can Select New Tag** field.
4. Click on **Save** and deploy your changes on your instance.<br><br>

**Collections**

When configuring a widget to select collections, the field that needs to be referenced is `contextData['request/bulk_collections']`.

1. Drag and drop a generic widget from the right to the grid.
2. Fill in the creation form.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-customize-the-bulk-edit-form/collections_widget_editor.png" alt="image" width="350"> -->

3. Fill in the Edit properties:

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>Document page provider name</th>
    <th><code>default_document_suggestion</code></th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td>Selection Formatter</td>
    <td><code>formatSelectedCollection</code></td>
    </tr>
    <tr>
    <td>Suggestion Formatter</td>
    <td><code>formatSuggestedCollection</code></td>
    </tr>
    </tbody>
    </table>

4. In the Custom properties part fill in the following fields:

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>restoreSeamCtx</th>
    <th>false</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td>operationId</td>
    <td>Collection.Suggestion</td>
    </tr>
    </tbody>
    </table>

5. Click on **Save** and deploy your changes on your instance.

    You should end up with something like this:

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-customize-the-bulk-edit-form/custom_bulk_edit.png" alt="image" width="350"> -->


## Customizing the Bulk Edit Versioning Policy

When users edit several documents at the same time using the bulk edit form, a new version of the documents is saved before applying the modifications. The default versioning policy is to create a minor version.

This versioning policy can be configured through the [versioning](http://explorer.nuxeo.org/nuxeo/site/distribution/latest/viewExtensionPoint/org.nuxeo.ecm.webapp.bulkedit.BulkEditService--versioning) extension point:

```
<extension target="org.nuxeo.ecm.webapp.bulkedit.BulkEditService"
  point="versioning">
  <versioning>
    <defaultVersioningOption>MINOR</defaultVersioningOption>
  </versioning>
</extension>
```

**Related Documentation**

- [JSF and Ajax Tips and How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_jsf-and-ajax-tips-and-how-to-index_index)
- [Layout and Widgets (Forms, Listings, Grids)](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_layouts-and-widgets-forms-listings-grids_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)
