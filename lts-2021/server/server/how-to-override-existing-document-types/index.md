---
"ft:title": "HOWTO: Override Existing Document Types"
"ft:originId": "nuxeo_nxdoc_2021_how-to-override-existing-document-types_index"
---
<!-- source: nxdoc\2021\how-to-override-existing-document-types\index.html -->

Any built-in document type can be overridden: you just have to use the good ID, inherit the good type and add some necessary schemas and facets. We provide a table that should give you all necessary information.

When inheriting from a document type, you inherit its schemas and facets. For instance, when inheriting from Document, you get the `dublincore` schema (that holds the title, description, modification date, ... metadata), as well as `common` (that holds the size of the doc) and `uid` (that holds version information and ID).

!!! Note
    **Deployment Mode:** Be careful to select the **Override** deployment mode from the **Advanced Configuration** section on the **Definition** tab of your document type in Nuxeo Studio. If you leave the **Merge** mode, you would get both your customizations and the default behavior of the document type instead of only your own customizations.

    <img src="../images/af70e650-bad0-4fbc-a718-aab947d1d67d.png" alt="Override Mode in Studio" width="250">


Below are the document types provided by the default Nuxeo Platform, the Document Management and Digital Asset Management modules.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Document type label</th>
<th>Document type ID</th>
<th>Inherits from</th>
<th>Necessary schemas</th>
<th>Necessary facets</th>
<th>Additional comments</th>
</tr>
</thead>
<tbody>
<tr>
<td>Audio</td>
<td>Audio</td>
<td>Document</td>
<td>common, dublincore, uid</td>
<td>Audio, Commentable, NXTag, Publishable, Versionable</td>
<td>Available when using the <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_digital-asset-management-dam_index">DAM addon</a>.</td>
</tr>
<tr>
<td>Collection</td>
<td>Collection</td>
<td>Document</td>
<td>common, dublincore, uid</td>
<td>Collection, NotCollectionMember, Versionable</td>
<td></td>
</tr>
<tr>
<td>Collections</td>
<td>Collections</td>
<td>Folder</td>
<td></td>
<td>NotCollectionMember</td>
<td></td>
</tr>
<tr>
<td>Domain</td>
<td>Domain</td>
<td>Folder</td>
<td>domain</td>
<td>NotCollectionMember, SuperSpace</td>
<td></td>
</tr>
<tr>
<td>File</td>
<td>File</td>
<td>Document</td>
<td>common, dublincore, file, files, uid</td>
<td>Commentable, Downloadable, HasRelatedText, Publishable, Versionable</td>
<td></td>
</tr>
<tr>
<td>Folder</td>
<td>Folder</td>
<td>Document</td>
<td>common, dublincore</td>
<td>Folderish</td>
<td></td>
</tr>
<tr>
<td>HiddenFolder</td>
<td>HiddenFolder</td>
<td>Folder</td>
<td></td>
<td>HiddenInNavigation</td>
<td></td>
</tr>
<tr>
<td>Note</td>
<td>Note</td>
<td>Document</td>
<td>common, dublincore, files, note, uid</td>
<td>Commentable, HasRelatedText, Publishable, Versionable</td>
<td></td>
</tr>
<tr>
<td>OrderedFolder</td>
<td>OrderedFolder</td>
<td>Folder</td>
<td></td>
<td>Orderable</td>
<td></td>
</tr>
<tr>
<td>Picture</td>
<td>Picture</td>
<td>Document</td>
<td>common, dublincore, uid</td>
<td>Commentable, HasRelatedText, NXTag, Picture, Publishable, Versionable</td>
<td>Available when using the <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_digital-asset-management-dam_index">DAM addon</a>.</td>
</tr>
<tr>
<td>Relation</td>
<td>Relation</td>
<td></td>
<td>dublincore, relation</td>
<td></td>
<td></td>
</tr>
<tr>
<td>Root</td>
<td>Root</td>
<td>Folder</td>
<td></td>
<td>NotCollectionMember</td>
<td></td>
</tr>
<tr>
<td>Section</td>
<td>Section</td>
<td>Folder</td>
<td>file</td>
<td>PublishSpace, SuperSpace</td>
<td>The SuperSpace facet is required for children documents to get default notifications configured in the <strong>Alerts</strong> tab.</td>
</tr>
<tr>
<td>SectionRoot</td>
<td>SectionRoot</td>
<td>Folder</td>
<td></td>
<td>HiddenInCreation, MasterPublishSpace, NotCollectionMember, SuperSpace</td>
<td></td>
</tr>
<tr>
<td>TemplateRoot</td>
<td>TemplateRoot</td>
<td>Folder</td>
<td></td>
<td>HiddenInCreation, NotCollectionMember, SuperSpace</td>
<td></td>
</tr>
<tr>
<td>Video</td>
<td>Video</td>
<td>Document</td>
<td>common, dublincore, uid, files</td>
<td>Commentable, HasStoryboard, HasVideoPreview, NXTag, Publishable, Versionable, Video</td>
<td>Available when using the <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_digital-asset-management-dam_index">DAM addon</a>.</td>
</tr>
<tr>
<td>Workspace</td>
<td>Workspace</td>
<td>Folder</td>
<td>file, files, publishing, webcontainer</td>
<td>SuperSpace</td>
<td>The SuperSpace facet is required for children documents to get default notifications configured in the <strong>Alerts</strong> tab.</td>
</tr>
<tr>
<td>WorkspaceRoot</td>
<td>WorkspaceRoot</td>
<td>Folder</td>
<td></td>
<td>HiddenInCreation, NotCollectionMember, SuperSpace</td>
<td></td>
</tr>
</tbody>
</table>

!!! Tip
    The Alert tab is currently only available on JSF UI, which is deprecated since Nuxeo Platform LTS 2019 (10.10). It is planned to be integrated in Nuxeo Web UI.


!!! Tip
    You can also browse the [contributions to the Type extension](https://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewExtensionPoint/org.nuxeo.ecm.core.schema.TypeService--doctype) for more document types.


**Popular How-Tos**

- [How to Add Complex Fields on Your Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-add-complex-fields-on-your-document-type_index)
- [How to use Trash Feature](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-use-trash-feature_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-index_index)

**Related Documentation**

- [Documents in Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_documents_index)
- [Data Modeling](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_data-modeling_index)
- [Available Facets](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_available-facets_index)
- [Lifecycle](https://docs.hyland.com/access?ft:originId=nuxeo_studio_life-cycle_index)
- [Schemas](https://docs.hyland.com/access?ft:originId=nuxeo_studio_schemas_index)
