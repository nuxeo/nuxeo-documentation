---
"ft:title": "How to Enable Quotas on Document Types"
"ft:originId": "nuxeo_nxdoc_2021_how-to-enable-quotas-on-document-types_index"
---
<!-- source: nxdoc\2021\how-to-enable-quotas-on-document-types\index.html -->

By default, [quotas](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_nuxeo-quota_index) are available on domains and workspaces only. It is possible to enable them on other document types using Nuxeo Studio.

1. [Create a new XML extension](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-contribute-to-an-extension_index) with the following content:

        <extension target="org.nuxeo.ecm.platform.actions.ActionService"
            point="filters">
          <filter id="QUOTA_MANAGABLE_DOCTYPES" append="true">
            <rule grant="true">
              <type>Folder</type>
            </rule>
          </filter>
        </extension>

    Replace `Folder` in the `<type>` element by the document type on which you want to enable quotas. You can have several `<type>` elements.

    !!! Note
        Note that MANAGABLE is misspelled in the filter id. This will be corrected in a future Nuxeo version, but the current misspelling will continue to work.



1. [Update your Nuxeo instance with the Studio customization](https://docs.hyland.com/access?ft:originId=nuxeo_studio_deploying-your-project-in-dev-mode_index).

!!! Tip
    If you don't want to use Studio and prefer using your IDE, you can just add a contribution with the XML above.


**Related documentations**

- [Nuxeo Quota](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_nuxeo-quota_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-index_index)
