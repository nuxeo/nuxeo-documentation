---
"ft:title": "HOWTO: Customize the Creation Form"
"ft:originId": "nuxeo_nxdoc_1010_how-to-customize-creation-form_index"
---
<!-- source: nxdoc\1010\how-to-customize-creation-form\index.html -->

In this tutorial you will learn how to configure the creation form in Web UI so that your document type with long labels will be displayed correctly.

![image](https://fast.wistia.com/embed/medias/18sk3v2r7i/swatch)

## Prerequisites

- The Nuxeo [Web UI addon](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-web-ui) installed on your instance.
- In Studio Modeler > **Settings** > **Application Definition**, make sure that **Nuxeo Web UI** is in the **Packages to Install** list.

## Create a New Theme

1. In Studio Designer, go to the **UI** > **Themes** menu.
2. Create a new Theme called `default` that will override the default one.

    <img src="../images/05392556-54e9-4eab-acf9-04fe919b36d1.png" alt="new-default-theme.png" width="350">

3. Add a new section called `/* Document Creation Window */`.<br> It should look like this:

         /* Document Creation Form */
         --nuxeo-document-create-selection-button: {
         @apply --layout-horizontal;
         min-width: calc(49% - 8px);
         height: 60px;
         padding: 10px;
         };
         --nuxeo-document-create-selection-icon: {
         height: 40px;
         };
         --nuxeo-document-create-selection-label: {
         margin: 0 10px;
         text-align: left;
         }

4. Click on **Save** at the top of the screen.

## Deploy Your Changes

1. You can now deploy your changes using the hot reload function of the [browser extension](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-dev-tools-extension_index).
2. Click on the **Create** button on your instance, the new creation window is displayed.
