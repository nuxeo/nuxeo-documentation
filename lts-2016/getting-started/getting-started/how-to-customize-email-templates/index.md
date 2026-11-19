---
"ft:title": "How to Customize Email Templates"
"ft:originId": "nuxeo_nxdoc_810_how-to-customize-email-templates_index"
---
<!-- source: nxdoc\810\how-to-customize-email-templates\index.html -->

An email template defines the content of an email that is sent to users under predefined circumstances. An email template is usually composed of text and variables. Typically, email templates are used to define the content of email alerts in the Nuxeo Platform.

## Creating an Email Template

**To create a new mail template:**

1. Go to **Templates > Mail Templates**.
2. Click on the **New** button to create a new mail template.
3. Give the mail template a ID and click **Next**.

    <img src="../images/STUDIO-mailTemplateCreation.png" alt="image" width="300">

4. In the text area, type the content of the mail. The content is usually composed of text and variables.

    <img src="../images/STUDIO-mailTemplateContent.png" alt="image" width="600">

5. When you're done, click **Save**. Your mail template is saved and can be used in [automation chains](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-create-an-automation-chain_index).

## Updating Default Alert Emails

Default templates for mail notifications can be updated. Just follow those steps:

1. Go to **Templates > Mail Templates**.
2. Click on the line of the mail template to be updated.
3. Update the content of the email that you want to be sent.

    <img src="../images/studio_mailtemplate_content_2.png" alt="image" width="600">

    If you want to copy from the default content of the template, you can have a look at it from [GitHub](https://github.com/nuxeo/nuxeo/tree/8.10/nuxeo-features/nuxeo-platform-notification/nuxeo-platform-notification-core/src/main/resources/templates).

4. Save.

## Making the Document Links in Notification Emails Point to the Web UI

On Nuxeo LTS 2016, in case both `nuxeo-jsf-ui` and `nuxeo-web-ui` packages are installed, the document links in notification emails point to the JSF UI. If you want to change this behavior to make them point to the Web UI you need to add the following [XML contribution](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-contribute-to-an-extension_index):

```
<component name="org.nuxeo.ecm.platform.url.service.DocumentViewCodecService.codecs.notificationDocId.webui">
<!-- If you contribute this extension in Nuxeo Studio, start copying from the line below. The component tag is not needed. -->
  <extension target="org.nuxeo.ecm.platform.url.service.DocumentViewCodecService" point="codecs">
    <documentViewCodec name="notificationDocId" enabled="true" prefix="doc"
        class="org.nuxeo.web.ui.url.codec.WebNotificationDocumentIdCodec" priority="1000" />
  </extension>
<!-- If you contribute this extension in Nuxeo Studio, stop copying from here. The component tag is not needed. -->
</component>
```

Note that the default `priority` value for the JSF UI contribution is 100 and that the highest priority wins.

See [NXP-20929](https://jira.nuxeo.com/browse/NXP-20929) for details.

**Related How-Tos**

- [How to setup a test SMTP server](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-setup-a-test-smtp-server_index)
- [How to Make Web UI the Default UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-make-web-ui-the-default-ui_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-index_index)

**Other Related Documentation**

- [Available Variables in Email Templates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_available-variables-in-email-templates_index)
