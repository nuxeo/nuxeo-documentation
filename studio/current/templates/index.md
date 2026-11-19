---
"ft:title": "Templates"
"ft:originId": "nuxeo_studio_templates_index"
---
<!-- source: studio\templates\index.html -->

## Document Templates

Document templates are used as conversion instructions, to render XML, HTML, CSV or any open format from a document or a list of documents, using specific rendering operations.<br> You can use document templates to:

- handle business data on content types and generate a nicer presentation for publishing, export, etc.
- create a file from document properties and create file on demand.

!!! Tip
    **disabling a feature:** To disable a feature, click on the toggle button at the top-right of your screen.

    <img src="../images/toggle-branding.png" alt="image" width="150">


For more information on Document Templates, discover [how to quickly generate a PDF using document template](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-quickly-generate-a-pdf-using-document-template_index) and check the [Nuxeo Template Rendering](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_template-rendering-addon_index) addon which is leveraging the templates mechanism.

## Mail Templates

A mail template defines the content of an email sent to users under predefined circumstances. A mail template is usually composed of text and variables. Typically, they are used to define the content of email alerts in the Nuxeo Platform.

It can be used in the "Notification > Send Email" operation, or when notification emails are sent during a workflow. It can also be used for any event occuring in the platform.

Mail templates can use properties from the Document object or the Workflow task properties.

When downloading the Nuxeo Platform, users will access some default mail templates. However, they can also create them manually.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Template</th>
<th>Usage</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>appReviewStarted</code></td>
<td>Informs users that review has started on a document.</td>
</tr>
<tr>
<td><code>defaultNotifTemplate</code></td>
<td>By default, informs users a document has been shared with them and that the sender wants them to see the document.</td>
</tr>
<tr>
<td><code>emailDocument</code></td>
<td>Informs users a document has been shared with them by its principal author.</td>
</tr>
<tr>
<td><code>modif</code></td>
<td>Informs users that a modification occurred on a document.</td>
</tr>
<tr>
<td><code>publish</code></td>
<td>Informs users of a publication.</td>
</tr>
<tr>
<td><code>subscriptionsUpdated</code></td>
<td>Informs users of their subscription to a document.</td>
</tr>
<tr>
<td><code>workflow</code></td>
<td>Indicates a summary of the action executed on a workflow instance.</td>
</tr>
<tr>
<td><code>workflowTaskAssigned</code></td>
<td>Informs users that a task has been assigned to them or to a group they belong to.</td>
</tr>
<tr>
<td><code>workflowTaskDelegated</code></td>
<td>Informs users that a task has been delegated to them or to a group they belong to.</td>
</tr>
</tbody>
</table>

For more information on Email templates, discover the available variables in mail templates and [how to customize them](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-customize-email-templates_index).

**Nuxeo Studio Community Cookbook**

- [Email Template Samples](https://github.com/nuxeo/nuxeo-studio-community-cookbook/blob/master/modules/nuxeo/email-templates-nuxeo)
