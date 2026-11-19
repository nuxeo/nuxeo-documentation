---
"ft:title": "Add a News Content View on Workspaces"
"ft:originId": "nuxeo_nxdoc_810_add-a-news-content-view-on-workspaces_index"
---
<!-- source: nxdoc\810\add-a-news-content-view-on-workspaces\index.html -->

In the section, we will:

- prepare a new tab for workspaces,
- override the default Workspace document type to customize it with the newly created tab.

!!! Tip
    For this section, it is recommended to take a look at the how-tos for a step-by-step approach:

    - [Define a new content view](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-define-a-new-content-view_index),
    - [How to Define a Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-define-a-document-type_index).


## Create a New Content View for Workspaces

1. Create a new content view called `NewsTab`.
2. Give it the following query filter: `ecm:isVersion = 0 AND ecm:currentLifeCycleState = 'approved' AND ecm:primaryType = 'News' AND ecm:path STARTSWITH ?` and add the query parameter: `#{currentDocument.path`}

    <img src="../images/contentview_NewsTab.png" alt="image" width="600">

3. In the **Results** tab, configure a table with 1 column and 2 two rows. First row is for the title (`dc:title`, with a text widget), second row is for the content (`news:body`, with an HTML widget).

    !!! Tip
        **Style your widget:** Don't hesitate to give CSS attributes to the text widget to customize its look. Here is an example of values you can type in the **Style** text box: `color:#4e9ae1;text-decoration:underline;font-weight:bolder;font-size:large;margin:15px 15px 15px 15px`



The view is done. Now we need to apply it to the Workspace document type. To do this, we need to override the default Workspace document type.

## Override The "Workspace" Document Type

1. Create a new document type:

    - featureID: `Workspace`
    - Extends: Folder

2. In the **Definition** tab:

    - Accepted Children Type: select Folder, Workspace, Note, File and OrderedFolder.
    - Show Create Child Action: checked.

3. In **Tabs** > **Content Views** tab: add a new tab configuration called `News` that uses the `NewsTab` content view and has order 1.

    <img src="../images/Tabs_ContentViews_Workspace.png" alt="image" width="600">

4. Edit the layouts to remove the default Studio warning.

[https://doc.nuxeo.com/nxdoc/810/implement-the-news-document/](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_implement-the-news-document_index)

[&#8594;](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_implement-the-news-publishing-process_index)
