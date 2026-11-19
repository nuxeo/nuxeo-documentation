---
"ft:title": "HOWTO: Write Reusable Automation Chains"
"ft:originId": "nuxeo_nxdoc_2021_how-to-write-reusable-automation-chains_index"
---
<!-- source: nxdoc\2021\how-to-write-reusable-automation-chains\index.html -->

You might have some automation chains in your project that all have a similar structure, meaning the same operations in the same order, the only difference being that the parameter values sent to the composing operations are different. Usually in this case, you can factorize your implementation using parameterized chains.

Let's take an example: You want to change the lifecycle of a document, while logging the company of the user who changed the document lifecycle state in the audit. If you want a chain that validates a document, you would write the following chain:

```
- Context.FetchDocument
- Document.SetLifeCycle:
    value: approve
- Audit.Log:
    event: test
    category: Automation
    comment: "@{CurrentUser.company}"
```

If you want to do it for each lifecycle changes (making it obsolete, or draft, ...), you would have to write several chains calling the `Document.SetLifeCycle` and `Audit.Log` operations.

**Or your can use a parameterized chain:**

1. Create a chain called `ChangeCaseStatus`.

        params:
        - transitionName:
            type: string
        - userPropertyToLog:
            type: string
        operations:
        - Context.FetchDocument
        - Document.SetLifeCycle:
            value: "@{ChainParameters['transitionName']}"
        - Audit.Log:
            event: test
            category: Automation
            comment: "@{CurrentUser.getProperty(ChainParameters['userPropertyToLog'])}"

    !!! Tip
        To declare the parameters of a chain, you can use the [Chain Parameters tab](https://docs.hyland.com/access?ft:originId=nuxeo_studio_automation-chains_index) of the Automation Chain feature in Nuxeo Studio. To reference a parameter's value inside the chain: `@{ChainParameters['parameterName']}`


2. Create a second chain that references the first chain with a `Run Chain` operation, using the `parameters` field. This second chain is used to approve document.

        - Context.RunOperation:
            id: ChangeCaseStatus
            isolate: 'false'
            parameters:
              userPropertyToLog: company
              transitionName: approve

    You can then leverage this chain with a user action.

3. Repeat step 2 to create as many chains as you need to follow the different lifecycle transitions.

**Popular How-Tos**

- [HOWTO: Export Data Using Document Template and Automation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-export-data-using-document-template-and-automation_index)
- [HOWTO: Fetch a Document by Its ID or Path](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-fetch-a-document-by-its-id-or-path_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-index_index)

**Related Documentation**

- [Automation in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_automation_index)
- [Content Automation Concepts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_content-automation-concepts_index)
- [Lifecycle in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_life-cycle_index)
- [User Actions in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_user-actions_index)

**Nuxeo Studio Community Cookbook**

- [Actions on Versioned Documents](https://github.com/nuxeo/nuxeo-studio-community-cookbook/tree/master/modules/nuxeo/actions-versioned-documents)
