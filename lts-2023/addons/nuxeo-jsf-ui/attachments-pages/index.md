---
"ft:title": "Attachments"
"ft:originId": "nuxeo_nxdoc_2023_attachments_index"
---
<!-- source: nxdoc\2023\attachments\index.html -->

!!! Note
    This addon is deprecated since Nuxeo Platform LTS 2019.


It is possible to add attachments to [Files](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_document-types_index) and [Notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_document-types_index) using the **Files** tab. This tab is available to users with at least Edit permission. There is no limit to the number of attachments.

**To add attachments to your document:**

1. Click on the **Files** tab.
2. Click on the **Add** button.
3. Select one or several files to attach to the document.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/attachments/attachments_files_tab.png" alt="image" width="400"> -->

4. Click on **Store uploaded files**. The files are attached to the document. The **Store uploaded files** button is not displayed anymore. The content of attachments is indexed and you can preview them from the **Summary** tab of the document.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/attachments/attachments_summary_tab.png" alt="image" width="500"> -->


**To remove attachments:**

1. Click on the **Files** tab.
2. Click on the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/delete.png) --> of the attachment to remove. The attachment is immediately deleted.

**Notes:**

- Attached files are not synchronized with [Nuxeo Drive](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_nuxeo-drive_index).
- There is no versioning option from the **Files** tab by default. This means that you need to edit the document and increment its version manually after you updated attachments to make sure they are saved in a new version of the document.

**How to enable the Files tab on custom document types?**

To enable the Files tab on your own document types, make sure it holds the schema `files`.
