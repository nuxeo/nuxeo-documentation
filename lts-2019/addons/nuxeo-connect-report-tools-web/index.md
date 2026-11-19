---
"ft:title": "Nuxeo Connect Report Tools Web"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2019"
"ft:locale": "en-US"
"ArchiveStatus": "Archived"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-connect-report-tools_index"
---
<!-- source: nxdoc\1010\nuxeo-connect-report-tools\index.html -->

[Nuxeo Connect Report Tools Web](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-connect-tools-report-web) is a Nuxeo addon that provides a graphical interface to use the [nuxeoctl command](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeoctl-and-control-panel-usage_index) `connect-report`. This command is available by default in the Nuxeo Platform and enables you to gather information that can be useful to understand the environment in which a bug or a problem can be reproduced.

## Installation

This addon requires no specific installation steps. It can be installed like any other package with [nuxeoctl command line](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installing-a-new-package-on-your-instance_index) or [from the Update Center](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installing-a-new-package-on-your-instance_index).

## Functional Overview

The `nuxeoctl connect-report` command and the Nuxeo Command Report Tools Web user interface gather information about your Nuxeo Platform server in a JSON file, so that you can easily forward this information to the Nuxeo support team.

The concatenated information include:

- Information about your server version
- The list of Nuxeo Packages on your server
- Environment information via JVM MBeans
- Information about your server configuration (templates, etc.)
- The list of contributions deployed on your server

As an administrator, go to `http://NUXEO_SERVER/nuxeo/site/connect-tools/` and follow the instructions displayed.
