---
"ft:title": "Parallel Document Workflow"
"ft:originId": "nuxeo_nxdoc_2023_parallel-document-workflow_index"
---
<!-- source: nxdoc\2023\parallel-document-workflow\index.html -->

!!! Note
    This addon is deprecated since Nuxeo Platform LTS 2019.


**The default parallel workflow**, called "Parallel document review", is an unordered workflow that enables to change the document's state after a consultation step. This means that participants can give their opinion on the document without having to wait for a previous participant to approve it.

The workflow is composed of the steps below:

1. A user wants to make a document go to the Approved lifecycle state, but would like to have the opinion of some other users. He executes a Parallel document review.
2. He selects the users he wants to consult about the document, select a due date and starts the review.

    The document is automatically locked for the review.

    The participants all get a consultation task at the same time.

3. Each participant goes on the document and indicates if he approves or rejects the document.
4. When all participants have provided their opinion, the initiator gets a summary of the consultation.
5. He can then approve the document or not.

    - If he approved it, the document changes state.
    - If he rejects it, the document stays at the Project lifecycle state.In both cases the document is automatically unlocked.


## Starting a Parallel Workflow

You need to have editing or management permissions to start a workflow, either parallel or serial.

**To start a parallel workflow**:

1. On the **Summary** tab, in the **Workflow process** section, select the parallel review and click on the **Start** button.

    The form to select the reviewers and start the workflow is displayed on the **Summary** tab. A **Show graph view** button is also available, that displays the workflow route in a pop-up window.

    A **Workflow** tab is now available on the document from which you can select reviewers, see the graph view but also see the current and previous tasks and [abandon the workflow](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_abandoning-a-workflow_index).

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/parallel-document-workflow/parallel-workflow-choose-participants-task-workflow-tab.png" alt="image" width="600"> -->

2. In the **Participants on the review** field, type the name of a user or a group you want to add on the workflow and select it in the drop down list. Repeat these two steps to add all the participants to the review. Optionally, drag and drop the participants to change their order on the workflow, or the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/action-delete.png) --> to remove them.
3. Type a comment for the reviewers, for instance if you want them to pay attention to a specific section of the document.

    !!! Tip
        **Tasks assigned to a group:** A task assigned to a group is displayed to all the members of the group. As soon as a member of the group approves or rejects the document, the task is completed and the workflow continues.


4. Select the due date by when the participants need to have reviewed the document.

    !!! Tip
        When the due date is passed, the consultation task is automatically closed to all reviewers that haven't provided their opinion on the document and the workflow goes to the next step: the initiator approval.


5. Click on the **Start the review** button to let participants give their opinion on the document.

    Only the **Show graph view** button remains on the **Summary** tab. The document is locked so that only the workflow initiator can edit the document.

    On the **Workflow** tab, the current task and the previous ones are displayed. All reviewers get a Consultation task in their Home Workflow tab.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/parallel-document-workflow/parallel-workflow-started-workflow-tab.png" alt="image" width="600"> -->


## Participating to a Parallel Workflow

After the workflow initiator has started the parallel workflow, two steps need to be completed:

1. Reviewers need to provide their opinion on the approval of the document: would they approve the document, reject it, or do they not have an opinion. That's the Consultation step, in which there is no order between the participants.
2. The Workflow initiator can then approve or not the document, after seeing the result of the consultation step. That's the Validation step.

### Reviewing the Document

After the workflow initiator started the workflow, all reviewers get a Consultation task displayed:

- In the My tasks gadget of their dashboard,
- In the Workflow tab of their Home.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/parallel-document-workflow/parallel-workflow-Home- Workflow-tab.png" alt="image" width="600"> -->


They also receive an email to inform them that they were assigned a task on a document:

> A task on the document Document_Title was assigned to you or to a group you belong to. You can consult the document following this link: Document_Title
>

The consultation task consists in saying if you would approve or reject the document, or if you have no opinion (N/A). All participants can review the document at any time: there is no order between them. But they need to review the document before the due date if they want to provide their opinion.

!!! Tip
    **Tasks assigned to a group:** A task assigned to a group is displayed to all the members of the group. As soon as a member of the group approves or rejects the document, the task is completed and the workflow continues.


**To review a document**:

1. In your **Home**, click on the **Workflow** tab.

    The list of tasks you have to do is displayed. Optionally click on the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/external.gif) --> to open the document in a new tab and consult it.

2. Click on the **Process** button.

    The Consultation task form is displayed in the Workflow tab. If you think that you won't be able to process the task, [delegate it](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_delegating-a-task_index) or [reassign it](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_reassigning-a-task_index)to another user. If not, switch to the next step.

3. Click on one of the buttons to provide your opinion on the document validation:

    - Approve: you agree with the document being approved;
    - Reject: you think that the document is not ready to be approved;
    - N/A: you are not concerned by the document or don't have an opinion about its validation.Your consultation task is done. The task is removed from your dashboard and your Workflow tab. On the document, the consultation is displayed in the Previous tasks of the Workflow tab.


!!! Tip
    **Other location to process the task:** The task form is also displayed on the document's Summary tab and its Workflow tab.


### Final Validation of the Document

When all reviewers have done their consultation task, the document goes back to the initiator of the review so he can see the opinion of the reviewers and approve or reject the document.
