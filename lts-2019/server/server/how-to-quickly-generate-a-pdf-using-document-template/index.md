---
"ft:title": "HOWTO: Quickly Generate a PDF Using Document Template"
"ft:originId": "nuxeo_nxdoc_1010_how-to-quickly-generate-a-pdf-using-document-template_index"
---
<!-- source: nxdoc\1010\how-to-quickly-generate-a-pdf-using-document-template\index.html -->

**Use case**: you want to get a PDF printable version of the data stored on your document as properties.

!!! Tip
    You may want to use [Nuxeo Platform Template Rendering addon](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_template-rendering-addon_index) for this use case. That module will allow a much better control on the look&feel of your generated PDF, using MS Word or Open Office templating.


**Method**: You will use a FreeMarker template to generate an HTML document, then use the PDF converter operation to generate the PDF, and then the Download operation for letting the user getting it.

1. In Studio, create the FreeMarker template (**Templates** > **Document template**). You can use the following sample for instance.

        <#list This as doc>

        <h1>${doc.title}</h1>

        <ul>

        <li>${doc.dublincore.description}</li>

        <li>${doc.dublincore.nature}</li>
        </ul>
        </#list>

2. Create a [user action](https://docs.hyland.com/access?ft:originId=nuxeo_studio_user-actions_index) on the document (in the [category](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_actions-display_index) you want).
3. Create the related automation chain (see [HOWTO: Create an Automation Chain](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-create-an-automation-chain_index)) with the following operations:

        - Context.FetchDocument
        - Render.Document:
            template: "template:MyDocumentTemplate"
            filename: output.ftl
            mimetype: text/html
            type: ftl
        - Blob.ToPDF
        - Seam.DownloadFile


**Popular How-Tos**

- [HOWTO: Export Data Using Document Template and Automation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-export-data-using-document-template-and-automation_index)
- [HOWTO: Fetch a Document by Its ID or Path](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-fetch-a-document-by-its-id-or-path_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-index_index)

**Related Documentation**

- [Automation in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_automation_index)
- [Content Automation Concepts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_content-automation-concepts_index)
- [Document Templates and Automation Rendering Service](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_document-templates-and-automation-rendering-service_index)
- [Template Rendering Addon](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_template-rendering-addon_index)
