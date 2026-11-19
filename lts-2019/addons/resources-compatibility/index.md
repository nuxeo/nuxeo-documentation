---
"ft:title": "Resources Compatibility"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2019"
"ft:locale": "en-US"
"ArchiveStatus": "Archived"
"ft:originId": "nuxeo_nxdoc_1010_resources-compatibility_index"
---
<!-- source: nxdoc\1010\resources-compatibility\index.html -->

The [Resources Compatibility add-on](https://connect.nuxeo.com/nuxeo/site/marketplace/package/resources-compat) provides backward compatibility with web resources (icons, JavaScript, ...) that have been removed from the previous LTS release of Nuxeo Platform.

It requires no specific installation steps. It can be installed like any other package [from the Marketplace or from the Admin Center](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installing-a-new-package-on-your-instance_index).

It allows you to keep using elements that we have removed from a version of the Platform to another, like icons, XHTML templates, images, etc, in your customizations. To know which resources it holds, you need to explore the nuxeo-resources-compat JAR from `$NUXEO/nxserver/bundles`.

For each LTS version, we provide a new version of the add-on that holds the resources that have been removed since the previous LTS version.

Once your platform is upgraded, we highly recommend that you take the resources you need and move them into a custom bundle. The resources-compat add-on is meant to help you keep compatibility as the platform and your project evolve, but is not meant to be a permanent solution.
