---
"ft:title": "HOWTO: Customize Nuxeo Mobile Workflow Tasks Layout"
"ft:originId": "nuxeo_client-apps_how-to-customize-nuxeo-mobile-workflow-tasks-layout_index"
---
<!-- source: client-apps\how-to-customize-nuxeo-mobile-workflow-tasks-layout\index.html -->

!!! Caution
    The Nuxeo Mobile application is deprecated.


Since the version 1.13.0 on iOS and 1.11.0 on Android, workflows defined in Nuxeo Studio can be processed by users from the mobile application.

To enable the processing of tasks on mobile devices, the [tasks mobile layout](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_workflow-task-layout_index) need to be defined.

## Prerequisites

Before you start, please follow this [how-to](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-workflow-tasks_index) to create a complete workflow.

<img src="../images/bf4f6004-b61e-4e48-9042-21451f163579.png" alt="mobile_workflows_WebUI_start" width="400">

## Define the Task Layout

The format of the layout is a JSON object with the list of task fields and properties to display. For more information on the format of the layout, read the [Workflow Task Layout](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_workflow-task-layout_index) documentation.

On the Studio Designer side:

1. Go to **Resources** tab
2. Under **Workflow** section, go to `contractvalidation`
3. click on **CREATE**<br> A pop-up window appears, select an **Empty File** with the name of the related task and the JSON format.

<img src="../images/ae86da20-cd15-4327-b2b6-a89b4c081f48.png" alt="HOW_TO_workflows_studio_create_json" width="400">

!!! Note
    The name of this file should match the filename of the `.html` task file.


Add the following content to this file to allow selecting the contract type in the task:

```
{
  "name": "nuxeo-task879",
  "layout": [
    {
      "metadata": [
        {
          "label": "Type of contract",
          "field": "type",
          "type": "directory",
          "properties": {
            "multivalued": false,
            "required": true,
            "placeholder": "Select the contract type...",
            "directoryName": "type",
            "type":"select"
          }
        }
      ]
    }
  ]
}
```

Save and deploy your package.

## Test Your Configuration

Open your Nuxeo Mobile application and set your local URL.<br> It can be found on IP tools according to your OS, ex: `http://172.16.32.75:8080`.

!!! Caution
    it will work only on Android as iOS will block any http connection except localhost. For iOS, there are third party tools such as [https://serveo.net/](https://serveo.net/) and [https://ngrok.com/](https://ngrok.com/) to easily have a https server.


On your Nuxeo Platform instance:

1. Create a document type Contract
2. Start a workflow contractValidation
3. Assign the review to Administrator.

Once it's done, on your mobile application:

1. Log in as `Administrator`<br> On the first page you can see your pending tasks.
2. Go to your task on the contract document and click on the overflow button > **Start Process**.

A task is assigned to the Administrator. When opening this task, it should look like this:

<img src="../images/5c41d39e-45bd-4272-aa46-58113d4dd1f6.png" alt="HOW_TO_workflows_task_result" width="500">

## Task Layout Example

Here is an example of an exhaustive task layout.

```
{
   "name": "nuxeo-task879",
   "layout": [
       {
           "metadata": [
               {
                   "label": "Text field",
                   "field": "contract_name",
                   "type": "text"
               },
               {
                   "label": "Text area",
                   "field": "contract_comment",
                   "type": "textarea"
               },
               {
                   "label": "Integer input",
                   "field": "contract_priority",
                   "type": "integer"
               },
               {
                   "label": "Double input",
                   "field": "contract_rating",
                   "type": "double"
               },
               {
                   "label": "Boolean (switch)",
                   "field": "contract_confidential",
                   "type": "boolean"
               },
               {
                   "label": "Html text",
                   "field": "type",
                   "type": "htmltext"
               },
               {
                   "label": "Date",
                   "field": "contract_expiration_date",
                   "type": "date",
                   "properties":{
                       "required":true
                   }
               },
               {
                   "label": "User picker",
                   "field": "contract_reviewers",
                   "type": "user",
                   "properties": {
                       "multivalued": true,
                       "required": true,
                       "placeholder": "Select reviewers",
                       "type": "suggest"
                   }
               },
               {
                   "label": "Group picker",
                   "field": "contract_reviewGroups",
                   "type": "group",
                   "properties": {
                       "multivalued": true,
                       "required": true,
                       "placeholder": "Select reviewers groups",
                       "type": "suggest"
                   }
               },
               {
                   "label": "User/Group picker",
                   "field": "contract_reviewUserGroups",
                   "type": "usergroup",
                   "properties": {
                       "multivalued": true,
                       "required": true,
                       "placeholder": "Select reviewers groups",
                       "type": "suggest"
                   }
               },
               {
                   "label": "Directory with selectable vocabulary",
                   "field": "contract_type",
                   "type": "directory",
                   "properties": {
                       "multivalued": false,
                       "required": true,
                       "placeholder": "Select the contract type...",
                       "directoryName": "type",
                       "type": "select"
                   }
               },
               {
                   "label": "Directory with search & suggestion",
                   "field": "contract_type",
                   "type": "directory",
                   "properties": {
                       "multivalued": false,
                       "type": "suggest",
                       "suggestionPlaceholder": "this is a suggestion",
                       "required": true,
                       "placeholder": "Select the contract type...",
                       "directoryName": "type"
                   }
               },
               {
                   "label": "Document suggestion (add 1 or more)",
                   "field": "contract_type",
                   "type": "directory",
                   "properties": {
                       "multivalued": true,
                       "type": "suggestAll",
                       "suggestionPlaceholder": "Add 1 or more documents",
                       "required": true,
                       "placeholder": "Add a document to the task"
                   }
               }
           ]
       }
   ]
}
```

For development purposes, you can directly edit the JSON files on your Nuxeo Server. The *task* layout is retrieved each time you view a document.

<!--
## Limitations

To be completed
-->

**Related Documentation**

- [Nuxeo Mobile documentation](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_nuxeo-mobile_index)
