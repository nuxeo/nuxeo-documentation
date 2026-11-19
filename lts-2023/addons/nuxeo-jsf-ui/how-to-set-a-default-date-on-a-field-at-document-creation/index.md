---
"ft:title": "HOWTO: Set a Default Date on a Field at Document Creation - JSF UI"
"ft:originId": "nuxeo_nxdoc_2023_how-to-set-a-default-date-on-a-field-at-document-creation_index"
---
<!-- source: nxdoc\2023\how-to-set-a-default-date-on-a-field-at-document-creation\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


A frequent requirement with documents is to set a default date on a field when showing the creation form. This how-to will teach you how to do it easily using Nuxeo Studio's [event handlers](https://docs.hyland.com/access?ft:originId=nuxeo_studio_event-handlers_index) and [automation chains](https://docs.hyland.com/access?ft:originId=nuxeo_studio_automation_index).

## Before You Start

Make sure that the Nuxeo JSF UI target package is checked in your project's Application Definition to get all the needed features in Nuxeo Studio.

## Creating the Event Handler

In Nuxeo Studio, go to **Automation** > **Event Handlers** and add a new event handler. Name it and click **Next**.

In the Event Handler Definition section, make sure to select the event "**Empty document created**". This event will be fired right before the document form creation is shown to the user.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-set-a-default-date-on-a-field-at-document-creation/Nuxeo Studio 2013-07-01 11-12-03.png" alt="image" width="350"> -->

In the Event Handler Activation section, you may add filters to define conditions for your event handler to be used. You may relate it to a certain document type for instance, especially if you need to fill a document type specific field.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-set-a-default-date-on-a-field-at-document-creation/Nuxeo Studio 2013-07-01 11-19-04.png" alt="image" width="350"> -->

## Creating the Associated Automation Chain

Now that you have setup when the event handler will take place, it is important to tell what it will do. To do so, in the Event Handler Execution section click on the button **Create**. Note that you may also use an existing automation chain if you created it previously.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-set-a-default-date-on-a-field-at-document-creation/Nuxeo Studio 2013-07-01 11-17-45.png" alt="image" width="300"> -->

Name your chain and click on **OK**.

In the automation chain, use the following operations and parameters:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Operation</th>
<th>Parameter</th>
<th>Value</th>
</tr>
</thead>
<tbody>
<tr>
<td>Fetch &gt; Context document(s)</td>
<td></td>
<td></td>
</tr>
<tr>
<td>Document &gt; Update property</td>
<td>Value</td>
<td><code>@{CurrentDate.calendar}</code></td>
</tr>
<tr>
<td></td>
<td>Xpath</td>
<td><code>schema:field</code></td>
</tr>
</tbody>
</table>

And that's it! Note that the previous parameter will set today's date, but you may use Nuxeo Studio's expression builder to change it. Many possibilities exist in that regard.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-set-a-default-date-on-a-field-at-document-creation/Nuxeo Studio 2013-07-01 11-36-25.png" alt="image" width="35"> -->

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-set-a-default-date-on-a-field-at-document-creation/Nuxeo Studio 2013-07-01 11-36-04.png" alt="image" width="300"> -->

**Related How-Tos**

- [Customize the Versioning and Comment Widget](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-customize-the-versioning-and-comment-widget-on-document-edit-form_index)
- [How to Add a JSF Form Validation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-add-a-jsf-form-validation_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)

**Related Documentation**

- [JSF UI Framework](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_jsf-ui-framework_index)
- [Form Layouts in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_form-layouts_index)
- [Layout and Widgets](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_layouts-and-widgets-forms-listings-grids_index)
- [Widget Definitions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_widget-definitions_index)
