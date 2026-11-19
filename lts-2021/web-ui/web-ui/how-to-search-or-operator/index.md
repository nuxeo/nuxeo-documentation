---
"ft:title": "HOWTO: Create Searches With OR Operator"
"ft:originId": "nuxeo_nxdoc_2021_how-to-search-or-operator_index"
---
<!-- source: nxdoc\2021\how-to-search-or-operator\index.html -->

This tutorial explains how to implement an `OR` operator within a custom search, using page provider predicates and Elasticsearch hints.

The goal of this page is to find all document in which the selected user is either the creator or one of the contributors.

## Prerequisites

You need a document type with at least two properties where you need to check if the value exists in one of the fields.

## Create a Page Provider

1. Create a page provider in **Nuxeo Studio Modeler**.
2. In this page provider, create a new predicate:

    1. In the **field** property, add any value, like `dc:creator`.
    2. Choose any suitable **operator** (`=` in this tutorial).
    3. In **hint index**, put the list of the fields on which the `OR` operator should be executed, separated by a comma.<br> In our case, it should be `dc:creator,dc:contributors`
    4. Leave the **hint analyzer** field empty because those fields are not analyzed at index time.
    5. Choose the relevant **hint operator**. For example, you can use the `match` operator, or the `simple_query_string` if you need to use wildcard characters for your searches.

    <img src="../images/64e2a367-ee96-4ae2-9f52-be4dc0f3c5b3.png" alt="predicate_editor.png" width="450">


## Create a Search Form and Result Layout

1. Click on the **Configure layouts in Designer** shortcut.
2. Generate the form and result layouts by clicking on the **Configure** button.
3. Bind a **Drawer Item Search** to the search elements.

<img src="../images/a2c42e88-cc9c-48f1-bc19-655391ccbc93.png" alt="studio_config.png" width="650">

## Hot Reload and Results

Here are the documents created by `User1`:

<img src="../images/0a8558fb-792f-4ffd-b825-cdc270c261d1.png" alt="doc_user1.png" width="650">

Here are the documents created by `User2`. You can note that some of them have `User1` as last contributor:

<img src="../images/22bf036b-d656-4c41-9242-8f409fc1003e.png" alt="doc_user2.png" width="650">

If you execute the search with `User1`, you find all the documents from the first screenshot, and the 2 documents edited in the second screenshot:

<img src="../images/87689532-69bb-425d-b11f-141c6ed6ec16.png" alt="search_user1.png" width="650">
