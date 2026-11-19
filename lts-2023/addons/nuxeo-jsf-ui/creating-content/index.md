---
"ft:title": "Creating Content"
"ft:originId": "nuxeo_nxdoc_2023_creating-content_index"
---
<!-- source: nxdoc\2023\creating-content\index.html -->

!!! Note
    This addon is deprecated since Nuxeo Platform LTS 2019.


By default, documents can be created in workspaces, templates and folders only. There are several ways to create documents in the Nuxeo Platform, either from the UI using forms, using drag and drop import from your desktop, or creating them directly from MS Office or OpenOffice. This section presents the different means that are available to you, either by default or using addons.

You need to have "edit" or "manage everything" permissions to create documents.

## Creating Content Using Forms

### Creating a Document Using the New Button

Creating a document using the **New** button enables you to select the type of document you want to create among all Nuxeo Platform's document types.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/creating-content/available-documents-workspace.png" alt="image" width="500"> -->

**To create a document using the New button:**

1. Click on the **New** button and click on the desired document on the pop-up.
2. Fill in the document's creation form and click on the **Create** button.

The **Summary** tab of the document is displayed.

### Creating Documents Using the Import Button

You can use the **Import** button to create one or several documents in a faster way.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/creating-content/import.png" alt="image" width="200"> -->

To create a document using the Import button, fill in the Import popup with the relevant information:

1. Select where to import the document (default is the current workspace).
2. Drag and drop the file(s) to import.
3. Fill in the relevant metadata if needed.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/creating-content/default_bulk_import.png" alt="image" width="500"> -->


The documents automatically takes the name of the uploaded files as their title. The documents have no description. You need to [modify the documents](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_editing-content_index) to fill in this field.

Depending on the uploaded file type, the system will create a note, a file or a picture.

Here are some examples of most commonly used item types and their output in Nuxeo:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Item type</th>
<th>Document created in Nuxeo</th>
</tr>
</thead>
<tbody>
<tr>
<td>Microsoft Office file</td>
<td>File</td>
</tr>
<tr>
<td>OpenOffice.file</td>
<td>File</td>
</tr>
<tr>
<td>.txt file</td>
<td>Note</td>
</tr>
<tr>
<td>Picture (.jpg, .png, etc)</td>
<td>Picture</td>
</tr>
</tbody>
</table>

### Importing Documents Using Drag and Drop

Drag and drop is based on the HTML 5 standard and is available on all browsers that support the HTML 5 Drag and drop, without extension. Basically, this includes all browsers supported by the Nuxeo Platform:

- Chrome - latest version
- Firefox - latest version
- Edge - latest version
- Internet Explorer 11
- Safari 9+

You can use drag and drop to easily import content into a workspace or just to create one document at a time. Two types of import are available:

- Quick import, that enables to quickly create documents in workspace
- Import with metadata, that enables to fill in metadata of the document(s) before they are created in the workspace

#### Quick Import of Documents

To import content into Nuxeo, drag an item from your computer and drop it into a workspace. The document is then automatically created in the workspace and its title is the name of the original file, and no metadata is filled in.

You can also drop files in your [worklist](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_editing-content_index). The document is then created in your personal workspace.

You can drag and drop one or more files of any type in Nuxeo.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/creating-content/HTML5-DnD.png" alt="image" width="650"> -->

#### Import with Metadata

It is possible to do a drag and drop import of documents with an additional step to fill in some metadata. This prevents you from editing the documents after the import is done.

**To import documents with metadata:**

1. Drag your file from your desktop to the workspace main area in the browser and wait for the drop aread to be highlighted in green to drop the file. The drop area is highlighted in blue.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/creating-content/smartDnD_stay.png" alt="image" width="600"> -->

    The file is uploaded. When the upload is done, a popup with a **Continue** button is displayed.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/creating-content/smartDnD_uploaded.png" alt="image" width="600"> -->

2. Click on the **Continue** button. The popup enables you to select if you want to do a quick import (smart import) or an import with metadata.
3. Select **Smart import with metadata** and click on the **Continue import** button.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/creating-content/smartDnD_import_selection.png" alt="image" width="600"> -->

    The metadata are displayed on the pop up window.

4. Fill in the metadata that you need and click on the **Continue** button.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/creating-content/smartDnD_metadata.png" alt="image" width="600"> -->

    The file is created with the filled in metadata.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/creating-content/smartDnD_done.png" alt="image" width="600"> -->


## Creating Content Using Nuxeo Drive

You can very easily import document by moving them from a desktop folder to a Nuxeo Drive folder, or creating office files directly in a Nuxeo Drive folder. Read the [Nuxeo Drive documentation](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_nuxeo-drive_index) for more information.

## Creating Content using Nuxeo CSV

Installing this addon adds a button **Import a CSV file** for all users that have at least the Edit permission on any document in which it is possible to import a file. By default, this means workspaces and folders. If you configured other documents types in which it is possible to import files, then the button **Import a CSV file** can also be available (see the page [How to Enable CSV Import on a Custom Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-enable-csv-import-on-a-custom-document-type_index)).

Read the [Nuxeo CSV documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-csv_index) for more information.

## Batch Import

This module is designed to offer support for multi-threaded import on a Nuxeo repository.

Read the [Nuxeo Bulk Document Importer documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-bulk-document-importer_index) for more information.

## Automated Metadata Extraction

The Nuxeo Platform enables to extract information from the uploaded files attached to a document and automatically fill in the document metadata at creation time. This enables you to leverage metadata existing outside the Nuxeo Platform to automatically categorize documents, preventing users from editing document to report these metadata. Automated metadata extraction is activated by default on [Nuxeo DAM](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_digital-asset-management-dam_index): The IPTC legend, copyright and source are used to automatically fill in the description, rights and source metadata of pictures.

Read the [Binary Metadata](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_binary-metadata_index) documentation for more information.

**Related pages**

- Nuxeo Drive
- [Nuxeo CSV](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-csv_index)

**Related How-Tos**

- [How to Customize the Bulk Import Form](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-customize-the-bulk-import-form_index)
- [How to Enable Drag and Drop and New Button on a Custom Content View](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-enable-drag-and-drop-and-new-button-on-a-custom-content-view_index)
