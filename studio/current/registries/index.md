---
"ft:title": "Registries"
"ft:originId": "nuxeo_studio_registries_index"
---
<!-- source: studio\registries\index.html -->

Nuxeo Studio provides a list of registries that you can complete with JSON instructions.

<img src="../images/d48e4a41-8dd8-4962-9ace-0edb1ad8f79b.png" alt="Studio Registries" width="200">

The goal of this section of Studio is to be able to complete Nuxeo Studio drop down lists and elements of the interface with additional elements that come from another Studio project or an Eclipse-based customization. For example, you can declare a document type in the registries. You can then declare new document types from that type, use it in Structure Templates, etc. You can also use registries to [declare new operations](https://docs.hyland.com/access?ft:originId=nuxeo_studio_referencing-an-externally-defined-operation_index) so that they appear in the Operations browser.

Examples are provided for each registry type.

!!! Tip
    Registries never impact what happens on the runtime when you deploy your plugins. They are only useful for configuring your Studio project screens (what you see in drop down lists and menus) and your Studio project validation rules.<br> For that reason, you can for instance only complete the "id" of a schema without the property detail, and you'll be able to assign this schema to a document type. But in that case you won't have the properties listed when editing some layouts on documents that hold this schema. You'll need to give the complete JSON definition for this.


**Related Documentation**

- [Referencing an Externally Defined Type](https://docs.hyland.com/access?ft:originId=nuxeo_studio_referencing-an-externally-defined-type_index)
- [Referencing an Externally Defined Operation](https://docs.hyland.com/access?ft:originId=nuxeo_studio_referencing-an-externally-defined-operation_index)
- [HOWTO: Contribute a New "User Registration Request" Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-contribute-a-new-user-registration-request-document-type_index)
- [HOWTO: Add a New Action Category on a Document Tab](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-add-a-new-action-category-on-a-document-tab_index)
