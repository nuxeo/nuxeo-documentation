---
"ft:title": "HOWTO: Fetch a Document by Its ID or Path"
"ft:originId": "nuxeo_nxdoc_2023_how-to-fetch-a-document-by-its-id-or-path_index"
---
<!-- source: nxdoc\2023\how-to-fetch-a-document-by-its-id-or-path\index.html -->

You can use the operation `Document.Fetch` when you want to fetch a given document by its ID, or by its path. Actually you won't probably have to use it frequently: most of the time you'll be working on the current document, or one of its children, or its parent, or on the result of a query.

Anyway, if you want to access a document by its path or its ID, just drop this `Fetch > Document` operation in the [operation chain editor](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-create-an-automation-chain_index), and either put:

- A path, like `/default-domain/workspaces/my-workspace`

    You will find the path of a document in its URL: It is the part of URL that starts with `/default-domain/...` (if you are in the default domain) and that finishes with the name of the document (most often its title without accents, space, ... and sometimes with some additional numbers).

- A computed path using a scripted instruction like `expr:/default-domain/sections+@{Document.path.substring("/default-domain/workspaces".length -1)}`

    This expression will give the path of a published document in the sections considering it has been published in the same place as in the workspaces.

- An ID like `76c69a54-0230-457a-b42c-e819d5ace862`

    You can get the ID of a document by clicking on the permanent link beside the title of a document in Nuxeo Platform.


**Popular How-Tos**

- [HOWTO: Export Data Using Document Template and Automation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-export-data-using-document-template-and-automation_index)
- [HOWTO: Fetch a Document by Its ID or Path](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-fetch-a-document-by-its-id-or-path_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)

**Related Documentation**

- [Automation screen in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_automation_index)
- [Content Automation Concepts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_content-automation-concepts_index)
- [Use of MVEL in Automation Chains](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_use-of-mvel-in-automation-chains_index)
