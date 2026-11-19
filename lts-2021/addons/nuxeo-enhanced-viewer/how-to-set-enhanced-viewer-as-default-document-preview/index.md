---
"ft:title": "HOWTO: Make the Enhanced Viewer the Default Previewer"
"ft:originId": "nuxeo_nxdoc_2021_how-to-set-enhanced-viewer-as-default-document-preview_index"
---
<!-- source: nxdoc\2021\how-to-set-enhanced-viewer-as-default-document-preview\index.html -->

This tutorial provides step by step instructions to replace the default Nuxeo previewer by the Enhanced Viewer. The instructions work for other use cases: it is possible to display the enhanced viewer in the task layout, or any other location where a document preview should be displayed.

## Prerequisites

Make sure that the [Nuxeo Enhanced Viewer](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-arender) addon is installed and configured on your Nuxeo instance.

## Enhanced Previewer Element

Nuxeo Web UI is built upon [Nuxeo Elements](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_nuxeo-elements_index). The Enhanced Viewer is displayed thanks to the `nuxeo-arender-page` element. It is composed of the following attributes:

- `visible`: Whether the element should be displayed or not.
- `name`: The component name.
- `document`: The document which should be displayed.

!!! Tip
    The `document` attribute is linked to a property of type `Object` (as in the document layouts for example).


## Modify the Default Previewer

We can have two approaches:

- Update the previewer for a specific document types
- Update the previewer for all document types

### For a Specific Document Type

1. Generate the layouts of the desired document in **Nuxeo Studio Designer** > **UI** > **Layouts**.
2. On the **View** layout, switch to code view and replace the line:<br>

        <nuxeo-document-viewer role="widget" document="[[document]]"></nuxeo-document-viewer>

    by

        <nuxeo-arender-page visible="true" name="enhanced-viewer" document="[[document]]"></nuxeo-arender-page>

3. Save and [deploy](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-dev-tools-extension_index).

### For All Document Types

1. In **Resources** > **UI**, create a new folder `custom-elements`.
2. In it, create a new element and name it `nuxeo-document-page` and copy/paste the code from the [Nuxeo Web UI GitHub Page](https://github.com/nuxeo/nuxeo-web-ui/blob/10.10/elements/document/nuxeo-document-page.html).
3. Replace the line:<br>

        <nuxeo-document-view document="[[document]]"></nuxeo-document-view>

    by

        <nuxeo-arender-page visible="true" name="enhanced-viewer" document="[[document]]"></nuxeo-arender-page>

4. In **Resources** > **UI**, add the following contribution to the `-bundle.html` file:

        <nuxeo-slot-content name="documentViewPage" slot="DOCUMENT_VIEWS_PAGES" order="10">
           <template>
             <nuxeo-filter
               document="[[document]]"
               expression="document.facets.indexOf('Folderish') === -1
                               && document.facets.indexOf('Collection') === -1"
               >
               <template>
                 <nuxeo-arender-page visible="true" name="enhanced-viewer" document="[[document]]"></nuxeo-arender-page>
               </template>
             </nuxeo-filter>
           </template>
         </nuxeo-slot-content>

5. Save your changes and [deploy your changes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-dev-tools-extension_index).

## Going Further

It is possible to create custom logic to display a specific document version. All needed is:

1. Create an automation scripting / chain which returns a document, using the `Document.GetVersion` operation.
2. Navigate to your document type layout.
3. Add the following operation to retrieve the current document (adapt the variable to the context):

        <nuxeo-operation id="getFirstVersion" op="javascript.AS_GetFirstVersion" input="[[document]]"></nuxeo-operation>

4. Add the `_valueChanged` observer on the `document` to execute the operation.

        document: {
                 type: Object,
                 observer: '_valueChanged'
        },

5. Add the document which needs to be displayed in the properties: `myFirstVersion: Object`.
6. Add the `_valueChanged` method:

        _valueChanged: function() {
             if (this.currentTaskDocument){
             this.$.getFirstVersion.input = this.currentTaskDocument;
             this.$.getFirstVersion.params = {};
             this.$.getFirstVersion.execute()
                 .then(function(result) {
                   this.myFirstVersion = result;
                  }.bind(this))
                 .catch(function (error) {
                 }.bind(this));
           }

7. Save your changes and [deploy](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-dev-tools-extension_index).
