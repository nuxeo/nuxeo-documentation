---
"ft:title": "HOWTO: Display Non-Folderish Documents (Files, Note, ...) in the Left Tree - JSF UI"
"ft:originId": "nuxeo_nxdoc_2021_how-to-display-non-folderish-documents-files-note-in-the-left-tree_index"
---
<!-- source: nxdoc\2021\how-to-display-non-folderish-documents-files-note-in-the-left-tree\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


The left tree is built using a query that is ran recursively. One of the clauses of the query makes sure that only folderish documents are displayed (`AND&nbsp;ecm:mixinType = 'Folderish'`). The query is defined in the "tree_children" page provider. See below a sample override of this query without the "Folderish" clause. You can contribute to the "providers" extension using the[XML Extensions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-contribute-to-an-extension_index) feature.

```
<require>org.nuxeo.ecm.webapp.pageproviders.contrib</require>

  <extension target="org.nuxeo.ecm.platform.query.api.PageProviderService"
    point="providers">

    <coreQueryPageProvider name="tree_children">
      <property name="maxResults">PAGE_SIZE</property>
      <pattern>
        SELECT * FROM Document WHERE ecm:parentId = ? AND ecm:isProxy = 0 AND
        ecm:mixinType != 'HiddenInNavigation'
        AND ecm:isVersion = 0 AND ecm:isTrashed = 0
      </pattern>
      <sort column="dc:title" ascending="true" />
      <pageSize>50</pageSize>
    </coreQueryPageProvider>
</extension>
```

You can adapt this sample so as to filter anything you would like to see or not in the left tree.
