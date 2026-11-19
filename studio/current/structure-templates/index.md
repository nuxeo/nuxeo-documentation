---
"ft:title": "Structure Templates"
"ft:originId": "nuxeo_studio_structure-templates_index"
---
<!-- source: studio\structure-templates\index.html -->

!!! Tip
    **Hyland University:** Watch the related content in Hyland University:<br> [Course on Content Model Design in Nuxeo Studio](https://university.hyland.com/courses/e4024)<br> [Expert Session on Content Modeling Options](https://university.hyland.com/courses/e4025)

    <img src="../images/27d822b7-7815-48e0-95ad-0ff102a284d2.png" alt="doctypes_university.png" width="450">


## Concept

When thinking of the structure of your repository, you might identify block of structures that will always be the same. For instance, when you create a Domain, you get subfolders Workspaces, Sections and Templates. You might also want such behavior when doing case management, so as to organize the structure of your case, ... Structure templates are actually a way of defining an automated structure that is bound to a folderish content type.

In simple words: "**Each time I create a document of such type, I will also instantiate children documents of this type and this type... with this ACL (security) configuration**". With Studio, you can contribute several of such rules.

Please note that there can be only one structure template for each document type, since it is meant to create a structure without prompting the user for a choice.

!!! Tip
    **disabling a feature:** To disable a feature, click on the toggle button at the top-right of your screen.

    <img src="../images/toggle-branding.png" alt="image" width="150">


## Creating a new Structure Template

To create a structure template, click on **New**.

<img src="../images/e196a381-b06c-40de-a554-a7dc479531ca.png" alt="New Structure Template" width="350">

- **Feature ID**: Technical ID of the feature
- **Target document type**: This drop down list identifies all the document types of the platform and the one(s) you have created (see [how to override an existing document type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_60_how-to-override-existing-document-types_index)).

## Editing a Structure Template

Once you have selected the target document type and clicked on **Next**, you will see the following pre-built structure.

<img src="../images/e26ccb42-7726-4d69-b498-8057bf109416.png" alt="Structure Template Domain" width="650">

- **Add**: Add another document type to the structure template.
- **ACL**:

    - **Add**: A pop-up window is displayed where you have to manage the permissions to this structure (see the documentation about [permissions](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_permissions_index)).
    - **Edit**: Edit an access control.
    - **Block Inheritance**: Block the permissions inheritance.
    - **Delete**: Delete an access control (you can select several lines at a time).


On every document type that you want to add to your structure, you will have to define the **node properties**.

<img src="../images/f3ee6e60-c1da-40e8-b067-5928ae04f3db.png" alt="Structure Template Workspace" width="650">

- **Node Type**: The ID node.
- **Node Name**: The name displayed in Studio.
- **Title**: The name of the document type displayed on your Nuxeo Platform.
- **Description**: The description of the document type. This description is here for information purposes.
