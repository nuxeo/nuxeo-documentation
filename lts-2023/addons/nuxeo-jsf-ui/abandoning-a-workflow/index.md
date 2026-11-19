---
"ft:title": "Abandoning a Workflow"
"ft:originId": "nuxeo_nxdoc_2023_abandoning-a-workflow_index"
---
<!-- source: nxdoc\2023\abandoning-a-workflow\index.html -->

!!! Note
    This addon is deprecated since Nuxeo Platform LTS 2019.


Only the workflow initiator and administrators can abandon a workflow.

Abandoning a workflow means canceling it. When you abandon a workflow, the lifecycle state of the document does not change. The modifications made on the document during the workflow are kept.

Abandoning the workflow can be done at any time. The workflow initiator can also decide to cancel the workflow when he gets an update request from the first reviewer. When the first reviewer [rejects the document](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_serial-document-workflow_index), it goes back to the initiator, who should then either edit the document and resubmit it, or cancel the review.

**To abandon a workflow:**

1. Click on the **Workflow** tab of the document.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/serial-document-workflow/workflow-choose-reviewers-task-workflow-tab.png" alt="image" width="600"> -->

2. Click on the **Abandon** button. A confirmation window pops up.
3. Click on **OK** to confirm abandon. The workflow is immediately canceled. The lifecycle state of the document does not change and the modifications done during the workflow are still saved.

**To cancel a workflow after an update request:**

1. From your dashboard, click on the document for which you have an update task in the "My tasks" gadget. The Summary tab of the document is displayed. It shows a "Your tasks" section.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/abandoning-a-workflow/workflow-back-to-intiator.png" alt="image" width="350"> -->

2. Click on the **Cancel the review** button. The workflow is immediately stopped. The lifecycle state of the document does not change and the possible modifications done during the workflow are still saved.

**Related Documentation**

- [Workflows user documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_workflows-jsf-ui_index)
- [Case Management with the Nuxeo Platform](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_case-management-with-the-nuxeo-platform_index)

**Customizing the workflow**

- [Workflow in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_workflow_index)
- [Workflow developer documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_workflow_index)
