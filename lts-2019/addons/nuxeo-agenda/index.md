---
"ft:title": "Nuxeo Agenda"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2019"
"ft:locale": "en-US"
"ArchiveStatus": "Archived"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-agenda_index"
---
<!-- source: nxdoc\1010\nuxeo-agenda\index.html -->

The [Nuxeo Agenda package](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-agenda) provides users with a new documents type "Event" that enables you to manage meeting lists and other events using an Agenda gadget.

## Installation

This addon requires no specific installation steps. It can be installed like any other package with [nuxeoctl command line](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installing-a-new-package-on-your-instance_index) or [from the Update Center](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installing-a-new-package-on-your-instance_index).

After the package is installed, a new document type is available from workspaces, called "Event". Users can then add an Agenda gadget on their dashboard.

<img src="images/nuxeo-agenda-document-type.png" alt="image" width="650">

## Functional Overview

The [Nuxeo Agenda package](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-agenda) provides users with a new documents type "Event" that enables you to manage meeting lists and other events using an Agenda gadget.

### Creating Events

Events can be created in workspaces and folders.

**To create an event:**

1. In the **Content** tab of the workspace, click on the **New** button.
2. On the window **Available document types**, click on the desired document.
3. Fill in the document's creation form.
4. Click on the **Create** button.

**To create an event from the Agenda Gadget:**

In the Agenda gadget, events can be created from the list view only.

1. On the Agenda gadget, click on the **Add** button.
2. Fill in the event creation form.

    <img src="images/agenda-creation-form-gadget.png" alt="image" width="300">

3. Click on the **Create** button.<br> The event is displayed in the list of the Incoming events.

**Events properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Title</td>
<td>Name of the event</td>
</tr>
<tr>
<td>Description</td>
<td>What the event is about</td>
</tr>
<tr>
<td>Start date</td>
<td>Date and time at which the event starts</td>
</tr>
<tr>
<td>End date</td>
<td>Date and time at which the event ends</td>
</tr>
<tr>
<td>Place</td>
<td>Where the event takes place</td>
</tr>
</tbody>
</table>

### Editing an Event

Events can be modified from the **Edit** tab. Unlike other documents, they don't have additional metadata from this tab, and users cannot choose to create a new version of the event when they edit it. The system automatically creates a new version of the event when it is modified.

**To modify the event:**

1. Click on the **Edit** tab of the event.
2. Modify the event's properties you want.
3. Click on **Save**.<br> The modifications are immediately available in the **Agenda** gadget. A new version of the event is automatically created by the system.

### Browsing Events

Events are displayed in the **Agenda** gadget, which shows all the events you have access to.

The gadget offers two views of the events list.

- The list view shows the events as a list. By default, it displays all the coming events, but you can choose to display on the day's events, all the events planned in the coming week or in the coming month. Click on **Day**, **Month**, **Week** or **Incoming** to change the list filter.

    <img src="images/agenda-gadget-list-view.png" alt="image" width="300">

- The Calendar view shows the events in a calendar. By default, the calendar shows a month calendar by default, but you can display only one week or one day. Click on **Day**, **Month**, **Week** to change the calendar view.

    <img src="images/agenda-gadget-calendar-view.png" alt="image" width="300">


To see the details of an event, click on the event's title from the Agenda gadget or from the **Content** tab of the workspace or folder. The event's **Summary** tab is displayed. You can then edit it, link it to other documents, comment it and tag it.

### Actions Available on Events

The features below are available on events:

- [Relations](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_editing-content_index)
- [Comments](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_collaborative-features_index)
- [Tags](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_tagging_index)
