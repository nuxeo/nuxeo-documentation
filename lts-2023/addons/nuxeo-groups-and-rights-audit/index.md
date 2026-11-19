---
"ft:title": "Nuxeo Groups And Rights Audit"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2023"
"ft:locale": "en-US"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-groups-and-rights-audit_index"
---
<!-- source: nxdoc\2023\nuxeo-groups-and-rights-audit\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


The [Nuxeo Groups and Rights Audit addon](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-groups-rights-audit) generates an Excel matrix listing every exported documents with permissions for each user.

## Installation

The Nuxeo Groups and Rights Audit package requires no specific installation steps. It can be installed like any other package [from the Marketplace or from the Admin Center](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_installing-a-new-package-on-your-instance_index).

After it has been installed, administrators have a new document action option available, called "Permission Audit Export".

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/nuxeo-groups-and-rights-audit/groups-rights-audit-export-link.png" alt="image" width="200"> -->

## Configuration

### Setting Up e-Mail Sending

The Nuxeo Groups and Rights Audit addon sends email to the administrator who requested the audit. So your Nuxeo server must be able to reach an e-mail server. This is the same configuration that the one required for the email alerts to work. See [how to enable e-mail alerts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_set-up-email-notification_index).

### Setting Up a Higher Timeout

The default timeout to process the export of rights is 1200 seconds (20 minutes). You can change this default timeout by adding the parameter `nuxeo.audit.acl.timeout` to the [nuxeo.conf file](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_configuration-parameters-index-nuxeoconf_index) and defining another value than 1200, like 3600 (1 hour) for instance.

**Related Documentation**

- [Nuxeo Groups and Rights Audit user documentation](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_nuxeo-groups-and-rights-audit_index)
- [Setup Best Practices](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_setup-best-practices_index)
- [Configuration Parameters Index (nuxeo.conf)](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_configuration-parameters-index-nuxeoconf_index)
