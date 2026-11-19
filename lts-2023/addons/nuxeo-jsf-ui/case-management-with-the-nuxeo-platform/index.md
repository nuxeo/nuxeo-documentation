---
"ft:title": "Case Management with the Nuxeo Platform"
"ft:originId": "nuxeo_nxdoc_2023_case-management-with-the-nuxeo-platform_index"
---
<!-- source: nxdoc\2023\case-management-with-the-nuxeo-platform\index.html -->

!!! Note
    This addon is deprecated since Nuxeo Platform LTS 2019.


The Nuxeo Platform used to feature a module dedicated to case management, called [Case Management Framework](https://www.nuxeo.com/solutions/case-management/). From the version 5.6 of the platform, the technology on which CMF was based, called Content Routing, has been integrated in the Platform by default to enable users to create their own routes without installing a specific module and leaving their regular content management environment.

So how to do case management with the Nuxeo Platform? It takes two steps:

1. Developers design the different workflows you need in [Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_index).
2. End users select the workflow they want to start and which users participate.

On the Studio side, developers can define the different steps of the workflow, how to go from a step to another, the different branches of the workflow, the actions available to users, their tasks etc. Their can also choose what information the Workflow tab of document should present, and how.<br> **Documentation: [Workflows in Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_workflow_index)**

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/case-management-with-the-nuxeo-platform/Workflow-in-studio.png" alt="image" width="650"> -->

After the Studio customizations have been deployed, users can make the documents go through the workflows from their usual Nuxeo Platform environment. An example of workflow is available by default on the Nuxeo Platform<br> **Documentation: [Default Nuxeo Platform Workflows](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_workflow_index)**

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/serial-document-workflow/workflow-choose-reviewers-task-workflow-tab.png" alt="image" width="650"> -->
