---
"ft:title": "Editing Content"
"ft:originId": "nuxeo_userdoc_2023_content-edit_index"
---
<!-- source: userdoc\2023\content-edit\index.html -->

Editing a document consists in modifying its content (i.e. the attached file of a file document, the text of a note, etc.), as well as simply editing the title, description or any property of the document.

You can also edit documents using Nuxeo Drive. For more information, see [Nuxeo Drive Editing Documents](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_nuxeo-drive_index).

## Editing Properties

Properties of the documents, a.k.a. metadata, ensure that the document is referenced more accurately. Some properties are automatically filled in by the system, but most of them need to be filled in by users. When you create a document (file, note, workspace, section, or any other document type), its properties are empty.

The Nuxeo Platform uses Dublin Core metadata by default, although not all of them are displayed to the user by default. Dublin Core metadata is:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Nature</td>
<td>Nature of the document. Values come from the nature <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_managing-vocabularies_index">vocabulary</a>.</td>
</tr>
<tr>
<td>Subjects</td>
<td>Topic(s) of the document. Values come from the I10nsubjects <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_managing-vocabularies_index">vocabularies</a>.</td>
</tr>
<tr>
<td>Rights</td>
<td>Information about the reproduction rights of the document. Rights informations often encompass Intellectual Property Rights and Copyright.</td>
</tr>
<tr>
<td>Source</td>
<td>The references of the resource from which the document&#x27;s content is derived (totally or partially).</td>
</tr>
<tr>
<td>Coverage</td>
<td>Information about the geographic reach of the document. Values come from the I10ncoverage <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_managing-vocabularies_index">vocabulary</a>.</td>
</tr>
<tr>
<td>Created at</td>
<td>Date automatically filled in by the system when the document is created.</td>
</tr>
<tr>
<td>Last modified at</td>
<td>Date automatically filled in by the system when the document is modified.</td>
</tr>
<tr>
<td>Format</td>
<td>Format of the document, if any is preferred.</td>
</tr>
<tr>
<td>Language</td>
<td>Language used in the document.</td>
</tr>
<tr>
<td>Expire on</td>
<td>Date on which the document stops being valid. Click on the calendar icon to select a date. This date is not indexed in the system. It is just in indication for users but it is not processed by the application.</td>
</tr>
<tr>
<td>Author</td>
<td>User who created the document. This field is automatically filled in by the system.</td>
</tr>
<tr>
<td>Contributors</td>
<td>Users who modified the document. This field is automatically filled in by the system.</td>
</tr>
<tr>
<td>Last contributor</td>
<td>Last user who modified the document. This field is automatically filled in by the system.</td>
</tr>
</tbody>
</table>

Although properties are not mandatory, filling them in will make your documents easier to find using [Nuxeo search engine](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_search_index).

**To edit a property:**

1. Click on the Edit button in the document actions toolbar <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/icons-index/edit-icon_web-ui.png" alt="image" width="16"> -->

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/content-edit/edit-metadata-web-ui.png" alt="image" width="250"> -->

2. Edit the metadata that you want.
3. Once it is done, click on **SAVE**.

## Moving Documents Using Drag and Drop

In a content view, drag and drop is available to move documents from a folderish document to another (like workspaces, folders, or collections).

1. From your folder view, select the document you want to move.
2. Click on the selected documents and drag them.
3. Drop them on the folderish document you want.

## Moving Documents Using the Clipboard

The clipboard lets you easily copy or move content from one location (workspace, folder, etc.) to another. You can add as many documents as needed to the clipboard: adding documents does not replace the previous selection, it only adds more to the clipboard list. <br>

!!! Tip
    Copying or moving content works in batches, meaning that the whole document list is copied or moved. It is therefore not possible to chose which document in the clipboard is to be copied or moved, or not. All documents in the clipboard are treated at once.


**Prerequisite:**

Copying and moving documents requires to have at least **Read** permission on the original document and **ReadWrite** permission in the target workspace (see [Permissions](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_permissions_index) page for more information).

**To copy or move document using the clipboard:**

1. On your instance, go to **Browse** > **Domain** and navigate to the desired source location (workspace, folder, etc.).
2. In View mode, display the content you want to add to the clipboard or directly check it from the list of documents.
3. Click on the **Add to Clipboard** <img src="../images/50110a52-8b6e-4cef-bbe4-929f8f49d450.png" alt="Moving Documents - Clipboard Button 2" width="25"> button displayed in the top bar. <br>

    <img src="../images/1bf6a419-74e9-4916-aaeb-2164850d18a8.png" alt="Moving Documents - Clipboard button" width="650">

    The selected content is added to the clipboard and the icon displays a notification icon <img src="../images/1e43e78d-4fa1-4d8e-8be9-ffb2f333785a.png" alt="Moving Documents - Clipboard Notification" width="25"> showing how much documents are in the clipboard.

    !!! Tip
        In the clipboard, the list of documents persists even when you log out and log back in.


4. Go back to **Browse** > **Domain** and navigate to the desired target location.
5. Go to **Clipboard**. <br> The list of added documents displays in the left panel.

    !!! Tip
        Click the **Remove** icon next to a document to remove it from the list.


    <img src="../images/26dc8718-0ed0-4f82-8d33-a0a961b438ff.png" alt="Moving Documents - Clipboard Actions" width="650">

6. Click on the:

    - **Copy** button to copy documents to the target location. <br> Documents are copied and are present in both source and target locations.
    - **Move** button to move documents to the target location. <br> Documents are moved from the source location to the target location. The source location is emptied of the selected documents.

        !!! Tip
            Both actions empty the clipboard.



**Working with copied documents**

Once documents have been copied or moved using the clipboard, please note that they have their own working logic. Applying tags, versions, comments, etc., on a copied document is done on the working document itself. It is not shared between the source and target document.

!!! Note
    We recommend ~500 files in copy and ~1000 files in move, to be sure that the operation is optimal and takes less than a minute.


## Managing Attachments

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/content-edit/replace.png" alt="image" width="300"> -->

### Replacing an Attachment

1. From your document view, click **More** <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/content-edit/more.png" alt="image" width="32"> --> then **Replace** <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/content-edit/replace-icon.png" alt="image" width="32"> -->.<br> The Replace File pop-up appears.
2. Drag and drop the file in the zone or click **Upload main file**.
3. Click **Replace**.

### Removing an Attachment

1. From your document view, click **More** <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/content-edit/more.png" alt="image" width="32"> --> then **Remove** <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/content-edit/remove-icon.png" alt="image" width="32"> -->.<br> The Remove File pop-up appears.
2. Click **Yes** to confirm.

## Commenting

Comments enable users to discuss the document and its evolution. To have better collaboration on content, users can create, edit, and delete threaded comments on documents.

### Creating a Comment

In the Comments section of the Document view, type your comment and click on <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/content-edit/comment-validate.png" alt="image" width="20"> -->

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/content-edit/comment-writing.png" alt="image" width="300"> -->

!!! Tip
    Please note that comments are not indexed yet.


### Replying to a Comment

You can reply to your comments and to comments from other users. However, replies cannot be indented further than a 2-level thread.

**To reply to a comment:**

Click on <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/content-edit/reply.png" alt="image" width="20"> --> next to the comment you want to reply to. Type your comment and click on <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/content-edit/comment-validate.png" alt="image" width="32"> -->

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/content-edit/reply-comment.png" alt="image" width="300"> -->

### Editing a Comment or a Reply

You cannot edit comments from other users. However, you can reply to them.

**To edit a comment or a reply:**

1. Click on **Edit**.
2. Modify your comment or reply and click on <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/content-edit/comment-validate.png" alt="image" width="32"> --> The mention (edited) will figure on your edited comment or reply.

### Deleting a Comment or a Reply

1. Click on <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/content-edit/more.png" alt="image" width="32"> -->
2. Click on **Delete**.

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/content-edit/comment-edit-delete.png" alt="image" width="300"> -->

    A confirmation pop-up appears.

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/content-edit/delete-pop-up.png" alt="image" width="300"> -->

3. Click on **Delete** to confirm. Your comment has been deleted.

!!! Caution
    Please note that when a comment is deleted, all related replies are deleted too. Also deleting a comment is a permanent action, they cannot be restored.
