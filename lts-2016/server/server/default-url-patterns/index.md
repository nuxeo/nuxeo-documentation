---
"ft:title": "Default URL Patterns"
"ft:originId": "nuxeo_nxdoc_810_default-url-patterns_index"
---
<!-- source: nxdoc\810\default-url-patterns\index.html -->

This page introduces the URLs used in Nuxeo Platform and tries to bind them to services/addons.

URLs:

- `/nuxeo/nxdoc`: navigation by document ID in Workspace tab
- `/nuxeo/nxpath`: navigation by document path in Workspace tab
- `/nuxeo/nxfile`: URL to download a file
- `/nuxeo/nxbigfile`: URL to download big files or automatic switch from nxfile if file size > 5 MB (default value)
- `/nuxeo/nxhome`: navigation under Home tab
- `/nuxeo/nxadmin`: navigation under Admin tab
- `/nuxeo/nxsearch`: navigation under Search tab
- `/nuxeo/nxdam`: navigation in DAM (when the DAM Nuxeo Package is installed)

The [complete list of contributions](http://explorer.nuxeo.org/nuxeo/site/distribution/Nuxeo%20Platform-8.10/viewExtensionPoint/org.nuxeo.ecm.platform.ui.web.rest.URLService--urlpatterns) can be browsed on the explorer.

Other URLs exposed by WebEngine module are of the form `/nuxeo/site/*` (where * is a service offered by a WebEngine module), please refer to [Default WebEngine Applications](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_default-webengine-applications_index) for the list of corresponding URLs.

Other URLs:

- `/nuxeo/atom/cmis` : CMIS service

**Other URL related documentation**

*[URLs for Files](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_urls-for-files_index)* [Navigation URLs](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_navigation-urls_index)
