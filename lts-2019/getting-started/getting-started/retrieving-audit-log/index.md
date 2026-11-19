---
"ft:title": "Retrieving Audit Log"
"ft:originId": "nuxeo_nxdoc_1010_retrieving-audit-log_index"
---
<!-- source: nxdoc\1010\retrieving-audit-log\index.html -->

**Goal**

Retrieve a document's audit log to gather its history. All actions made on a document are stored in this audit log for security review purpose.

**Prerequisites**

- Create the `skynet-ai-maintenance` contract. See [Manipulating Documents](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_manipulating-documents_index)

**Procedure**

1. Create a file called `getDocumentAudit.js` with the following content.

        #!/usr/bin/env node
        const Nuxeo = require('nuxeo');
        const nuxeo = new Nuxeo({
            auth: {
                method: 'basic',
                username: 'Administrator',
                password: 'Administrator'
            }
        });
        let docToFetch = '/default-domain/workspaces/North America/awesome-tech/skynet-ai-maintenance';
        nuxeo.repository()
            .fetch(docToFetch)
            .then(doc => {
                return doc.fetchAudit();
            })
            .then(audit => {
                console.log(`Document's audit log is as follows:`);
                console.log(audit);
            })
            .catch(error => {
                console.log(`Apologies, an error occurred while retrieving the document's audit log.`);
                console.log(error);
            });

2. Save and run:

        $ node getDocumentAudit.js


!!! Tip
    **Learn more:**

    - [Audit](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_audit_index)


[Managing Files](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_managing-files_index)

[Using Renditions &#8594;](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_using-renditions_index)
