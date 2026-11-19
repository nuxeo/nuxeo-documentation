---
"ft:title": "Direct Edit"
"ft:originId": "nuxeo_client-apps_nuxeo-drive-direct-edit_index"
---
<!-- source: client-apps\nuxeo-drive-direct-edit\index.html -->

Direct Edit enables to edit any of your document's content even if they are not synchronized. To be able to use correctly Direct Edit you need the Drive addon on your server and you must turn on Drive on your computer. This saves you the fastidious steps of opening your document, modify it and reimport it on your platform.

The icon looks like <img src="../images/drive-webui-direct-edit.png" alt="image" width="20"> on Web-UI and ![image](../images/drive-jsf-direct-edit.png) on JSF-UI.

!!! Note
    In Web UI 10.10, Direct Edit has a new icon:

    <img src="../images/3179306b-0a11-48a6-afbf-f695f9ae3645.jpg" alt="Direct Edit" width="20">


**To edit a document locally from the web interface:**

1. On the document in the Nuxeo Platform, click on the **Direct Edit icon** on the document **View** on Web UI and on the **Summary** tab on JSF UI.<br> The document opens in its native application (OpenOffice.org for an .odt file for instance).

    !!! Note
        If you plan to work on the document for some time, you can easily lock it from the Metadata edit popup (see the section Metadata Edit).<br> Note that depending on your OS and the file format, the document can be automatically locked. This is still a beta feature of Direct Edit, known to currently work on macOS and Windows.


2. Edit the document and save the modifications. Modifications are saved in the Nuxeo Platform directly.
3. Close the document.
