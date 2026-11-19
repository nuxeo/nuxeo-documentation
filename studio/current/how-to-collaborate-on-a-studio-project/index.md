---
"ft:title": "HOWTO: Collaborate on a Studio Project"
"ft:originId": "nuxeo_studio_how-to-collaborate-on-a-studio-project_index"
---
<!-- source: studio\how-to-collaborate-on-a-studio-project\index.html -->

This tutorial explains how two users can work at the same time on a Studio Project. The two users will work on the `master` branch and in [Simple save mode](https://docs.hyland.com/access?ft:originId=nuxeo_studio_commit-preferences_index).

<img src="../images/simple_save_mode.png" alt="image" width="200">

!!! Tip
    **Hyland University:** Watch the related courses on Hyland University<br>[Course on Branch Management](https://university.hyland.com/courses/e4012).<br>

    <img src="../images/university-source-control.png" alt="image" width="450">


!!! Tip
    If you are not familiar with the revision control concept, you may want to have a look at the [branch management](https://docs.hyland.com/access?ft:originId=nuxeo_studio_branch-management_index) documentation before you start.


## Working Collaboratively

### First User

The first user wants to change the branding on the `master` branch.

1. Go to **Branding** > **Login Page**,
2. Modify the background image of your login page and click on **Save**. A message will appear at the top-right corner of your page, indicating that your changes are committed and pushed.

### Second User

Let's say that the second user wants to create a new document type on the `master` branch.

1. Go to **Content Model** > **Document Types**,
2. [Create a new document type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-define-a-document-type_index) and click on **Save**.

In the simple save mode, a pull action is automatically performed each time you refresh your project to let you get the modifications of the other users.

## Conflicts

Two users may modify the same file, which generates a conflict. When it happens, a window pops up where users can select the version that they want to keep and complete the merge.

<img src="../images/6eb82721-c84a-49cb-9f91-a110f48743e6.png" alt="Merge Popup" width="650">

## Discover More

If you are familiar with the revision control concept, other save modes are available in the [Commit Preferences](https://docs.hyland.com/access?ft:originId=nuxeo_studio_commit-preferences_index) page in Studio:

- **Intermediate** mode allows you to stack several changes before sharing them, and define a custom message for the set of changes made.
- **Advanced** mode is the ideal mode for a configuration review.

If you are interested in trying other save modes, please contact your sales representative to activate them.

<img src="../images/sources-management.png" alt="image" width="650">

!!! Tip
    Want to go further? Have a look at [How to Work with Maintenance Branches](https://docs.hyland.com/access?ft:originId=nuxeo_studio_how-to-work-with-maintenance-branches_index).


**Related Studio Documentation**

- [Commit Preferences](https://docs.hyland.com/access?ft:originId=nuxeo_studio_commit-preferences_index)
- [Branch Management](https://docs.hyland.com/access?ft:originId=nuxeo_studio_branch-management_index)
- [Working in Studio Modeler](https://docs.hyland.com/access?ft:originId=nuxeo_studio_working-in-studio_index)

**Related How-Tos**

- [How to Implement Features Using Branches](https://docs.hyland.com/access?ft:originId=nuxeo_studio_how-to-implement-features-using-branches_index)
- [How to Work with Maintenance Branches](https://docs.hyland.com/access?ft:originId=nuxeo_studio_how-to-work-with-maintenance-branches_index)
