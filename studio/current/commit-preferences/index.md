---
"ft:title": "Commit Preferences"
"ft:originId": "nuxeo_studio_commit-preferences_index"
---
<!-- source: studio\commit-preferences\index.html -->

!!! Tip
    **Watch the related courses on Hyland University:** [Course on Branch Management](https://university.hyland.com/courses/e4012).

    <img src="../images/university-source-control.png" alt="image" width="450">


Commit Preferences enable you to define the way you want to work with your co-workers. Some screens and behaviors are conditioned by the save mode that you select. Depending on your save mode, you can perform different actions from the status bar at the bottom of Studio's screen.

<img src="../images/sources-management.png" alt="image" width="650">

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Mode</th>
<th>Save</th>
<th><img src="../images/commit.png" alt="" width="32"></th>
<th><img src="../images/pull.png" alt="" width="32"></th>
<th><img src="../images/push.png" alt="" width="32"></th>
<th>Recommended for</th>
</tr>
</thead>
<tbody>
<tr>
<td>Simple</td>
<td>Manual</td>
<td>Automatic</td>
<td>Automatic if no conflict</td>
<td>Automatic</td>
<td>Testing or single development</td>
</tr>
<tr>
<td>Intermediate</td>
<td>Manual</td>
<td>Manual</td>
<td>Automatic if no conflict</td>
<td>Automatic</td>
<td>Developers</td>
</tr>
<tr>
<td>Advanced</td>
<td>Manual</td>
<td>Manual</td>
<td>Manual</td>
<td>Manual</td>
<td>Developers familiar with revision control concepts</td>
</tr>
</tbody>
</table>

Define the commit policy that is applied when saving changes by selecting your save mode:

- **Simple**: When you click on the **Save** button, your local changes are immediately committed, with the following default commit message, `Update <Feature type>/<Feature name>` and pushed to the common branch. You don't have any control on commits history. A **Pull** action is automatically performed each time you refresh the project. However you are only notified by the **Pull** <img src="../images/pull.png" alt="image" width="32"> icon if a conflict appears when you save.
- **Intermediate**: Your local changes are saved as a work in progress and you need to manually make them available on the common branch. You have to manually commit your local changes. They are then automatically pushed to the common branch. When you have no Work In Progress an automatic Pull is performed each time you refresh your project.
- **Advanced**: Your local changes are saved as a work in progress. You have to manually commit your local changes by clicking on the **Commit** icon <img src="../images/commit.png" alt="image" width="32"> .Then, you have to manually push them to the common branch by clicking the **Push** icon <img src="../images/push.png" alt="image" width="32">.

**Related Documentation**

- [Working in Studio Modeler](https://docs.hyland.com/access?ft:originId=nuxeo_studio_working-in-studio_index)
- [Branch Management](https://docs.hyland.com/access?ft:originId=nuxeo_studio_branch-management_index)

**Related How-to**

- [HOWTO: Collaborate on a Studio Project](https://docs.hyland.com/access?ft:originId=nuxeo_studio_how-to-collaborate-on-a-studio-project_index)
- [HOWTO: Implement Features Using Branches](https://docs.hyland.com/access?ft:originId=nuxeo_studio_how-to-implement-features-using-branches_index)
- [HOWTO: Work with Maintenance Branches](https://docs.hyland.com/access?ft:originId=nuxeo_studio_how-to-work-with-maintenance-branches_index)
