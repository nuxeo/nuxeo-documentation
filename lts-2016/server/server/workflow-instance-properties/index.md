---
"ft:title": "Workflow Instance Properties"
"ft:originId": "nuxeo_nxdoc_810_workflow-instance-properties_index"
---
<!-- source: nxdoc\810\workflow-instance-properties\index.html -->

This page describes information that is persisted on a workflow instance.

## Workflow Variables

A workflow instance can persist some custom variables that can be used all along the workflow life.

These are properties of the document of type 'DocumentRoute' stored on a dynamic [facet](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_available-facets_index), in a schema named as following:

- the name of the schema (and its prefix too): `var_$WorkflowModelName`,

Usual property types are available beside complex properties that are currently disabled.

Workflow variables can be accessed from the automation context during the execution of the process using the context variable `WorkflowVariables["my_variable"]`. They can be updated using the Automation operation [Set Workflow Variable](http://explorer.nuxeo.org/nuxeo/site/distribution/Nuxeo%20Platform-8.10/viewOperation/Context.SetWorkflowVar).

## Availability

The workflow availability information is stored on the workflow instance. This filter is actually an [action filter](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_actions-links-buttons-icons-tabs-and-more_index) used to control the visibility of workflow models in the list of workflows displayed by the widget type "Workflow Process" (the widget that displays the list of workflows that can be started). Note that it is not currently used at low level for controlling the right for a user to execute a workflow.
