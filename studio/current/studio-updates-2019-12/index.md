---
"ft:title": "December 2019"
"ft:originId": "nuxeo_studio_studio-updates-2019-12_index"
---
<!-- source: studio\studio-updates-2019-12\index.html -->

## Released Changes

### Layout Inheritance

In Studio Designer, layouts mimic the document type you inherit from:

- When your document type inherits from a default document type like File for instance, layouts look just like a Web UI file instead of a generic one.
- When it inherits from a custom document type, we copy what you configured for it whenever possible in order for you to start from the basis you expect.

Default document types are handled too: for instance when overriding a folderish document, the view layout now provides configuration you can easily tweak.

### Other Noteworthy Mentions

- Studio shows a popup to re authenticate whenever your session has ended to prevent any configuration loss ([NXS-5485](https://jira.nuxeo.com/browse/NXS-5485)).
- Workflow node variable constraints are correctly saved ([NXS-5583](https://jira.nuxeo.com/browse/NXS-5583)).
