---
"ft:title": "How to Inherit Metadata from a Parent Document"
"ft:originId": "nuxeo_nxdoc_810_how-to-inherit-metadata-from-a-parent-document_index"
---
<!-- source: nxdoc\810\how-to-inherit-metadata-from-a-parent-document\index.html -->

There are cases where you want a document to inherit some metadata values from its parent. In general, the goal is to benefit from the creation context of a document to infer some metadata values. For example, you can set a `project_id` metadata on your document type and on the workspace (or any type of container). Then your document type can inherit the project id value from its parent workspace. This is also useful when most of your documents are captured via Nuxeo Drive. Since Drive doesn't allow the setting of metadata values, you can only infer them from parent containers.

In this how-to, we will implement an event handler that will listen to the creation of documents. If the created document matches some predefined criteria, the listener will execute a content automation chain. The chain will copy the Dublincore "source" metadata value from the workspace to the created document.

!!! Tip
    To maintain inheritance, you need to use the event "Document Updated" and select the children document you want to update. This approach would work with a few documents below your parent documents only. For a larger number of documents, you should consider a lower level approach.


## Prerequisite

To complete this how-to, you need the elements below to be already configured in your Nuxeo Studio project.

- A document type called [`DocumentationItem`](https://doc.nuxeo.com/nxdoc/810/implementing-documentation-items/).

## Creating the Event Handler

**To implement the metadata inheritance listener:**

1. Create a new **Event Handler** (see [how to bind an automation chain to an event handler](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-create-an-automation-chain_index)).
2. Fill in the filtering information below:

    - Events: Document created
    - Current document has one of the types: `DocumentationItem`

3. Create the corresponding automation chain (see below for the chain parameters).

## Creating the Automation Chain

[Create an automation chain](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-create-an-automation-chain_index) with the following operations and parameters:

```
- Context.FetchDocument
- Context.PushDocument
- Document.GetParent:
    type: Workspace
- Context.SetVar:
    name: sourceValue
    value: "@{Document[\"dc:source\"]}"
- Context.PopDocument
- Document.SetProperty:
    xpath: "dc:source"
    save: "true"
    value: "@{sourceValue}"
```

**Popular How-Tos**

- [How to Create an Automation Chain](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-create-an-automation-chain_index)
- [How to Fetch a Document by Its ID or Path](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-fetch-a-document-by-its-id-or-path_index)
- [How to Set a Default Value on a Date Field of a Task Form](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-set-a-default-value-on-a-date-field-of-a-task-form_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-index_index)

**Related Documentation**

- [Automation In Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_automation_index)
- [Content Automation Concepts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_content-automation-concepts_index)
- [Events and Listeners in developer documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_events-and-listeners_index)
- [Event Handlers in Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_event-handlers_index)
