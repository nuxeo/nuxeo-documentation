---
"ft:title": "Starting a Workflow on a Document"
"ft:originId": "nuxeo_userdoc_2023_document-workflow_index"
---
<!-- source: userdoc\2023\document-workflow\index.html -->

You need to have editing or management permissions to start a workflow on a document.

## Serial Document Review

1. Go on the document that you want to review.
2. Click on the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/workflow_web-ui.png) -->.
3. On the pop-up, select the **Serial document review** from the drop down list and click on **Start**.<br> Two info bars are displayed at the top of the document to inform that a process has been started on this document and that you have a task to process. Clicking the **View Graph** button displays the workflow route in a pop-up window.<br>

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/document-workflow/process-serial-review-web-ui.png" alt="image" width="500"> -->

4. Click on the **Process** button.<br> The task view of the document displays:

    - the content of the document
    - the document attachments
    - the task form

5. In the **Participants** field, type the name of a user or a group you want to add on the workflow and select it in the drop down list. Repeat these two steps to add all the participants to the review. Optionally click or the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/action-delete.png) --> to remove them.
6. Select the type of review you want to do:

    - **Simple review**: The document's state will not change
    - **Validation**: When all the reviewers have approved the document, it goes to the **Approved** lifecycle state.

7. Click on **Start review** once everything is ready, to let participants approve or reject the document.

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/document-workflow/participants-review-web-ui.png" alt="image" width="300"> -->


## Parallel Document Review

1. Go on the document that you want to review.
2. Click on the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/workflow_web-ui.png) -->.
3. On the pop-up, select the **Parallel document review** from the drop down list and click on **Start**.<br> Two info bars are displayed at the top of the document to inform that a process has been started on this document and that you have a task to process. Clicking the **View Graph** button displays the workflow route in a pop-up window.<br>

    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/document-workflow/process-parallel-review-web-ui.png" alt="image" width="500"> -->

4. Click on the **Process** button. <br> The task view of the document displays:

    - the content of the document
    - the document attachments
    - the task form

5. In the **Participants** field, type the name of a user or a group you want to add on the workflow and select it in the drop down list. Repeat these two steps to add all the participants to the review. Optionally click on the icon <!-- ![image](https://doc.nuxeo.com/assets/userdoc/2023/icons-index/action-delete.png) --> to remove them.
6. Type a comment for the reviewers, for instance if you want them to pay attention to a specific section of the document.
7. Select the due date by when the participants need to have reviewed the document.

    !!! Tip
        When the due date is passed, the consultation task is automatically closed to all reviewers who haven't provided their opinion on the document and the workflow goes to the next step: the initiator approval.


    <!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/document-workflow/participants-parallel-review-web-ui.png" alt="image" width="300"> -->

8. Click on **Start Review** to let participants give their opinion on the document. <br> The document is locked so that only the workflow initiator can edit the document.<br> On the **Task** tab and on the dashboard, the current task and the previous ones are displayed. All reviewers get a Consultation task in their dashboard and task tab.
