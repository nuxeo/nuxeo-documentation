---
"ft:title": "HOWTO: Customize Dashboard"
"ft:originId": "nuxeo_nxdoc_1010_web-ui-dashboard_index"
---
<!-- source: nxdoc\1010\web-ui-dashboard\index.html -->

The Web UI dashboard is the default starting page of the application and is defined by [nuxeo-home.html](https://github.com/nuxeo/nuxeo-web-ui/blob/9.10/elements/nuxeo-home.html).

<img src="../images/DASHBOARD.png" alt="image" width="600">

It is composed of four sections:

- A table to browse recently edited documents
- A list to access pending tasks
- A table to browse recently viewed documents
- A table to browse favorites documents

## Overriding the Dashboard

To use your own dashboard, you can deploy and override `nuxeo-home.html` in your own bundle as described in [HOWTO: Deploy Additional Web UI Resources](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_web-ui-deployment_index).

**Related Documentation**

- [HOWTO: Create Custom Dashboard Entries](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_howto-create-custom-dashboard-entries_index)
