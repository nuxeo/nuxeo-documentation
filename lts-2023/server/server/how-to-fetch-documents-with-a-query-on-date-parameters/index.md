---
"ft:title": "HOWTO: Fetch Documents with a Query on Date Parameters"
"ft:originId": "nuxeo_nxdoc_2023_how-to-fetch-documents-with-a-query-on-date-parameters_index"
---
<!-- source: nxdoc\2023\how-to-fetch-documents-with-a-query-on-date-parameters\index.html -->

In this how-to we will see how to make it possible to process a list of document depending on a date parameter. An example would be how to display or do an operation on all documents expiring in less than 3 months.

!!! Tip
    This how-to requires knowledge about:

    - [Document Types Definition](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-define-a-document-type_index),
    - [Automation chains](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_content-automation-concepts_index),
    - [Event handlers](https://docs.hyland.com/access?ft:originId=nuxeo_studio_event-handlers_index),
    - [Content views](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-define-a-new-content-view_index). <br> Customization done in this how-to relates to the Nuxeo Platform's JSF UI. Before continuing:
    - Make sure to select JSF UI in Nuxeo Studio's [application definition](https://docs.hyland.com/access?ft:originId=nuxeo_studio_application-definition_index) screen.
    - [Install the nuxeo-jsf-ui package](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_installing-a-new-package-on-your-instance_index) in your Nuxeo Platform instance.


## Creating Dedicated Properties

The first step is to add date-type properties to our document type. We will use these new properties as a landmark for our future queries. Let's say we want to recall the expiring date 3 months before it happens.

To know more about how to define a document type and add properties check out the page [How to Define a Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-define-a-document-type_index).

1. Create a new document type called "mydocumenttype".
2. In the **Schema** tab of the document type, add two date-type properties:

    - "expiring_date",
    - "recall_expiring_date".

        <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-fetch-documents-with-a-query-on-date-parameters/schema-date-medatata.png" alt="image" width="600"> -->

3. In the **Creation Layout** and **Edit Layout** tabs, add the expiring_date property. Make sure that the expiring date is mandatory during creation.

## Filling in the Properties

It would be possible to let users fill the recall date manually. But it is more interesting to update it when the document is created or updated.

### Filling in the Properties When the Document Is Created

Let's create an automation chain that first copies and saves the "expiring_date" to the "recall_expiring_date" property. Then the chain withdraws three months to the "recall_expiring_date".

#### Automation Chain

Create the following automation chain:

```
- Context.FetchDocument
- Document.SetProperty:
    xpath: "mydocumenttype:recall_expiring_date"
    save: "true"
    value: "@{Document[\"mydocumenttype:expiring_date\"].clone()}"
- Context.RunScript:
    script: "Document['mydocumenttype:recall_expiring_date'].add(2,-3);"
- Document.Save
```

!!! Tip
    Save time by pressing the "switch editor" button in your automation chain, paste the YAML definition provided earlier, and switch again to see the result. For more informations on the `add()` parameter, you can take a look on the [Calendar Java Class documentation](http://docs.oracle.com/javase/8/docs/api/java/util/Calendar.html).


#### Event Handler

You can then [bind the automation chain to any event or action](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-create-an-automation-chain_index) you want. For example, to fill in the "recall_expiring_date" when the document is created, create a new event handler with the following properties:

- **Events**: Document created
- **Current document has one of the types**: mydocumenttype

### Updating the Property Automatically When the Document Is Modified

It is also possible to have the "recall_expiring_date" updated when a user modifies the document. The chain will be similar to the one used for the creation of the document, but will not include any "save" step.

!!! Note
    A chain called upon the modification of a document should not include a save-related operation. A save operation calls document modification events and the chain would run into an infinite loop.


#### Automation Chain

Create the following automation chain:

```
- Context.FetchDocument
- Document.SetProperty:
    xpath: "mydocumenttype:recall_expiring_date"
    save: "false"
    value: "@{Document[\"mydocumenttype:expiring_date\"].clone()}"
- Context.RunScript:
    script: "Document['mydocumenttype:recall_expiring_date'].add(2,-3);"
```

#### Event Handler

Create a new event handler with the following properties:

- **Events**: Before document modification
- **Current document has one of the types**: mydocumenttype

## Using the Property in a Query

The "recall_expiring_date" is most commonly useful in the two following cases:

- To display all documents expiring soon, using a content view;
- To launch operations on the documents after a predefined period of time, using automation chains.

### Listing Expiring Documents Using a Content View

In content views the way to fetch all documents for which the "recall date" is outdated is to define the query filter.

1. On the [**Query & form** tab of your content view](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-define-a-new-content-view_index), define your query filter.

        ecm:mixinType != 'HiddenInNavigation' AND ecm:isVersion = 0 AND mydocumenttype:recall_expiring_date <= DATE ?

2. Define the date query parameter:

        #{currentDate.toString()}

    !!! Tip
        You will probably want to add other criteria to you query filter:

        - Adding `ecm:currentLifeCycleState` will only fetch documents in the appropriate lifecycle state.
        - Adding `ecm:path` will only fetch documents located at the specified folder.

        You may refer to the [NXQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nxql_index) documentation for an exhaustive options list.


3. Click on the **Results** tab and select the relevant information to display on the result table. For instance:

    - Title with link,
    - Expiring date,
    - Recall expiring date,
    - Lifecycle state.


You can then leverage this [new content view in a tab](https://docs.hyland.com/access?ft:originId=nuxeo_studio_documents_index) on a custom folder document type for instance.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-fetch-documents-with-a-query-on-date-parameters/expiring-documents-content-view.png" alt="image" width="600"> -->

### Processing Expiring Documents Using an Automation Chain

If you want to make an operation on all the documents that expire soon, you will use an automation chain. This chain will start with the **Fetch > Document.Query** operation It will produce a list of documents that operations accepting documents can use.

Let's take the example of an automation chain doing the following steps:

1. Fetching all visible documents whose "expiring date" is outdated;
2. Deleting these documents ([moving them to the trash](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-use-trash-feature_index)).

The chain will look like that:

```
- Document.Query:
    query: "SELECT * FROM Document WHERE ecm:mixinType != 'HiddenInNavigation' AND ecm:isVersion = 0 AND ecm:isTrashed = 0 AND mydocumenttype:expiring_date <= DATE '@{CurrentDate.format(\"yyyy-MM-dd\")}'"
    language: NXQL
- Document.SetLifeCycle:
    value: delete
- Seam.Refresh: {}
```

**Popular How-Tos**

- [How to Define a New Content View](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-define-a-new-content-view_index)
- [Fetch a Document by Its ID or Path](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-fetch-a-document-by-its-id-or-path_index)
- [How to Create an Automation Chain](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-create-an-automation-chain_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)

**Related Documentation**

- [Automation screen in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_automation_index)
- [Content Automation Concepts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_content-automation-concepts_index)
- [Content views in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_content-view-query-and-form-tab_index)
- [Use of MVEL in Automation Chains](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_use-of-mvel-in-automation-chains_index)
