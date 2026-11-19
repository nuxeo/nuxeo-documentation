---
"ft:title": "Event Handlers"
"ft:originId": "nuxeo_studio_event-handlers_index"
---
<!-- source: studio\event-handlers\index.html -->

!!! Tip
    **Watch the related courses on Hyland University:** [Implement Business Logic](https://university.hyland.com/courses/e4055)

    <img src="../images/7c0aebe9-3299-4784-becf-72725a332e68.png" alt="implement-business-logic.png" width="450">


## Concept

To let you understand what event handlers are we can do a parallel with:

- Triggers in a database,
- Events on event-based programming patterns like in VBA, JavaScript, ...

!!! Tip
    **disabling a feature:** To disable a feature, click on the toggle button at the top-right of your screen.

    <img src="../images/toggle-branding.png" alt="image" width="150">


You'll read more about event handlers in the [developer documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_events-and-messages_index).

## Creating an Event Handler

<img src="../images/a585c4fa-d4b7-4221-8418-45b1ed378eb8.png" alt="Event Handler Creation" width="500">

- **Feature ID**: The id of the document type. Will be used as the technical Id at generation.

## Editing an Event Handler

<img src="../images/982a88a2-314d-4729-b8fa-1714eb3bb0c7.png" alt="Event Handler Edition" width="400">

### Event Handler Definition

- **Events**: Select a list of events for which the automation chain referenced later will be processed. If you don't find the event you are looking for, you can add a new one [using the registries.](https://docs.hyland.com/access?ft:originId=nuxeo_studio_registries_index)
- **Is Asynchroneous**: The automation chain bound to the event will be processed asynchroneously, outside the transaction. More details on the [developer documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_events-and-messages_index).This is an advanced option, most of the time you won't check this option.

### Event Handler Enablement

See the [Filtering Options Reference Page](https://docs.hyland.com/access?ft:originId=nuxeo_studio_filtering-options-reference-page_index).

### Event Handler Execution

- **Selecting an existing operation**: the selected automation chain will be executed for the events selected in the Event Handler definition section

**Related pages in other documentation**

- Events and Listeners
- [Common Events](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_common-events_index)
- [Scheduling Periodic Events](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_scheduling-periodic-events_index)
- [How to Inherit a Metadata from a Parent Document](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-inherit-metadata-from-a-parent-document_index)
