---
"ft:title": "Nuxeo Admin Console"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-admin-console_index"
---
<!-- source: nxdoc\2023\nuxeo-admin-console\index.html -->

The Nuxeo admin console is an addon that provides a dedicated UI for system administrators to get an overview of the system and perform common tasks like reindexing documents.

## Installation

This addon requires no specific installation steps. It can be installed like any other package with [nuxeoctl command line](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_installing-a-new-package-on-your-instance_index) or [from the Marketplace](https://connect.nuxeo.com/nuxeo/site/marketplace).

!!! Tip
    The package id for this addon is `nuxeo-admin-console`.


### What It Is

As a Nuxeo system administrator, the admin console is your go-to application to support your users on a daily basis and maintain your Nuxeo instance in production. Through an easy to use UI, it provides a full set of capabilities to leverage our [management REST API endpoint](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_management-endpoint_index) tasks easily on individual documents and at scale.

### What It Is NOT

- A monitoring and observability application. Nuxeo provides a wide set of [metrics for observability](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_observability_index) that leverage market standards, allowing you to leverage your monitoring tool of choice for this use case.
- A functional administration tool. Options like managing users or vocabularies for instance can be achieved from [Nuxeo Web UI](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_administration_index).
- A developer focused application. Applications like our [browser extension for developers](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-dev-tools-extension_index) and [Nuxeo CLI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-cli_index) help with that.
- A way to get the logs of your instance. Reasons for that:

    - Since we run Nuxeo apps as a cluster, we need to aggregate all the logs from all the systems in a single place, including logs from services like [Nuxeo Enhanced Viewer](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-enhanced-viewer_index). A single Nuxeo instance cannot get this information, so the admin console cannot handle that. Their display is managed in the [cloud console](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-cloud_nuxeo-cloud-customer-console_index) for our cloud customers. Self-managed customers can leverage their observability tool of choice.
    - Logs configuration usually varies depending on the type of environment. The [cloud console](https://docs.hyland.com/access?ft:originId=nuxeo_nuxeo-cloud_nuxeo-cloud-customer-console_index) offers this option.


## Functional Overview

Once installed, the Nuxeo admin console can be accessed through a dedicated URL: `[YOUR-NUXEO-SERVER-URL/nuxeo]/nuxeoadmin`. Only `administrators` can access this interface. Using an account without adminstrator level displays an error message.

![image](../images/admin-console-access-refused.png)

### Warning on login

A warning popup on login cautions users about tools potentially impacting application performance and can be disabled to prevent future displays.

![image](../images/admin-console-warning.png)

### Homepage

The homepage provides a quick view into the essential information of your Nuxeo instance:

- Probes and their status to see if all components are running
- Version information and cluster enablement information

![image](../images/admin-console-home-page.png)

### Checking the Status of System Components

The homepage provides a concise list of [probes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_health-check_index) to check the health of the various system components. For a full list with detailed information and the possibility to launch a check on them individually, you can see the `Probes` menu.

![image](../images/admin-console-home-page.png)

<!-- ![image](https://doc.nuxeo.com/assets/nxdoc/nuxeo-admin-console/admin-console-access-probes-details.png) -->

### Document Reindexing

The `Elasticsearch Reindex` menu lets you reindex documents with Elasticsearch or OpenSearch. You can reindex documents:

- Individually
- From a folder: all documents in that folder and below are reindexed
- From a [NXQL query](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nxql_index)

When using the `Folder` and `NXQL Query` options, the admin console warns you about the consequences and the expected duration of this action.

![image](../images/admin-console-confirm-elasticsearch-reindex.png)

### Picture Renditions Generation

The `Picture Renditions Generation` menu lets you recompute picture views for documents. You can recompute picture views:

- Individually
- From a folder: all documents of type picture in that folder and below are recomputed
- From a [NXQL query](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nxql_index)

![image](../images/admin-console-picture-renditions.png)

When using the `Folder` and `NXQL Query` options, the admin console warns you about the consequences and the expected duration of this action.

![image](../images/admin-console-confirm-picture-recompute.png)

### Video Renditions Generation

The `Video Renditions Generation` menu lets you recompute video conversions for documents. You can recompute video conversions:

- Individually
- From a folder: all documents of type video in that folder and below are recomputed
- From a [NXQL query](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nxql_index)

You can optionally specify one or several conversion names to recompute and whether or not to recompute all video information by setting `Information to recompute`. Only missing information will be recomputed if it is set to `false`

![image](../images/admin-console-video-renditions.png)

When using the `Folder` and `NXQL Query` options, the admin console warns you about the consequences and the expected duration of this action.

![image](../images/admin-console-confirm-video-recompute.png)

### Thumbnails Generation

The `Thumbnails Generation` menu lets you recompute thumbnails for documents. You can recompute thumbnails:

- Individually
- From a folder: all documents of type video in that folder and below are recomputed
- From a [NXQL query](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nxql_index)

![image](../images/admin-console-thumbnails-generation.png)

When using the `Folder` and `NXQL Query` options, the admin console warns you about the consequences and the expected duration of this action.

![image](../images/admin-console-thumbnails-generation.png)

### Fulltext Reindexing

The `Fulltext Reindex` menu lets you run extraction of all binaries (blobs) referenced by documents. This can be done:

- Individually
- From a folder: all documents of type video in that folder and below are recomputed
- From a [NXQL query](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nxql_index)

The default query skips proxies without fulltext and avoids extraction from documents without downloadable binaries. This can be configured optionally by setting `Empty fulltext index of binaries for excluded documents` (default: false) to nullify binary fulltext on excluded documents.

![image](../images/admin-console-fulltext-reindex.png)

When using the `Folder` and `NXQL Query` options, the admin console warns you about the consequences and the expected duration of this action.

![image](../images/admin-console-confirm-fulltext-reindex.png)

### Monitoring an Action

Any action triggered through the admin console uses the [bulk action framework](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_bulk-action-framework_index), making them highly scalable. Once an action is triggered, a confirmation is provided with a bulk action command id.

![image](../images/admin-console-action-launched.png)

You can click on the `See Status` button to follow how the bulk action is proceeding.

In addition, the command id can be copied to retrieve its status later using the `Bulk Action Monitoring` menu. Note that the bulk action id won't be remembered, so you may want to store it in a safe place if you intend to monitor it later on.

![image](../images/admin-console-bulk-action-monitor.png)

### Stream Management

The Streams feature provides a robust interface for monitoring, analyzing, and managing real-time data streams within your application. With a suite of specialized tabs, Streams empowers users to gain deep insights into stream processing, performance, and consumer activity.

- [Stream Management](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-admin-console-streams_index)

### Configuration Properties

A new Configuration Properties section has been added to the Nuxeo Admin Console.ï¿½This enhancement provides administrators with a centralized view of all configuration properties available for the current Nuxeo instance and its environment. By consolidating these settings in one location, the Admin Console now offers improved clarity, easier troubleshooting, and greater transparency into the platform’s operational configuration. This update ensures that all platform‑level configuration properties are easily accessible directly within the Admin Console UI.

![image](../images/ConfigurationProperties.png)

### Bundles Management Page

A new Bundles page is now available in the Admin Console. This page lets administrators view the runtime distribution and all deployed bundles in one place, including bundle names, versions, and revisions. It also provides search and pagination capabilities to make navigation easier.

Startup warnings and errors are displayed directly within the page, helping administrators identify and troubleshoot issues more quickly.

This feature restores bundle visibility that was previously available in the legacy JSF-based administration interface.

![image](../images/BundlesManagementPage.png)

## Going Further

Additional management options are not yet exposed into the admin console and are only available at this stage using the [management REST API endpoint](https://docs.hyland.com/access?ft:originId=nuxeo_rest-api_1_management-endpoint_index). Please refer to the documentation for an exhaustive list.

## Nuxeo Admin Console Release Notes

Discover what's new on Nuxeo Admin Console in the

- [Release Notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_admin-console-release-notes_index)
