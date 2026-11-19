---
"ft:title": "Bootstrap Your Document Management Project"
"ft:originId": "nuxeo_nxdoc_810_bootstrap-your-document-management-project_index"
---
<!-- source: nxdoc\810\bootstrap-your-document-management-project\index.html -->

Due to the business flavor of most of the projects made with Nuxeo Platform it is not possible to draw a general approach that would be the good one in 100% cases. We try to give a few hints here.

## Get an Instance of Nuxeo Platform

[Download the Nuxeo Platform](http://www.nuxeo.com/downloads/) and [install it](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_installation_index) on site. You can also subscribe to the trial offer to get access to Nuxeo Studio and easily customize your Nuxeo Platform instance.

!!! Tip
    **Related Documentation:**

    - [Installation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_installation_index)


## Branding

Once you have your Nuxeo Platform instance running, spend one hour customizing the look'n feel: change the logo, the colors, customize the login page to start making the Platform your own.

!!! Tip
    **Related Documentation:**

    - [Branding](https://docs.hyland.com/access?ft:originId=nuxeo_studio_branding_index)
    - [Online UI Style Guide](http://showcase.nuxeo.com/nuxeo/styleGuide/)


## Hierarchy of the Repository

Organize the hierarchy of the repository so that it seems like a good base for some use cases. Folderish documents such as workspaces and folders can hold metadata like any other document. You should start thinking about your folders typology and if there is a hierarchy frequent pattern, it can be [adressed with structure templates.](https://docs.hyland.com/access?ft:originId=nuxeo_studio_structure-templates_index) By default you have domains that contain workspaces, sections, etc... this behavior can be completely redefined and is for most of the deployments. For exemple Nuxeo repository can be used with just a hierarchy of "Folder" document types, from the root of the repository.

At this stage, you don't need to be extensive, just the initial folders and how the hierarchy will be evolving in the normal use of the product.

!!! Tip
    **Related Documentation:**

    - [Document Types](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_810_document-types_index)
    - [Browsing Content](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_810_browsing-content_index)


## User Management

The Nuxeo Platform can be plugged to a wide range of directories and authentication systems natively (SAML, LDAP, AD, CAS) or through connectors (Shibboleth, Kerberos, etc.). You can then define what groups you'll be needing in your application and from which source.

!!! Tip
    **Related Documentation:**

    - [Authentication and User Management](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_authentication-and-user-management_index)
    - [How to Add Custom LDAP Fields to the UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-add-custom-ldap-fields-to-the-ui_index)


## Security

Think of how you want to set up the security on your documents. The most standard way is to [base it on ACLs](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_810_managing-permissions_index) (either on folders, or also on documents itself), but you can also go further using [Security policies](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_security-policy-service_index).

!!! Tip
    **Related Documentation:**

    - [Nuxeo Security System](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_nuxeo-security-system_index)
    - [Managing Permissions](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_810_managing-permissions_index)


## Document Capture

Standard ways are based on forms and drag and drop, but you may also have some third-party feeding, for instance by a digitization platform, or from an ERP. You need to clearly identify what will be the most frequent way for your use cases and pay specific attention to it. We provide tools like [watch folder importers](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_nuxeo-bulk-document-importer_index), [REST APIs](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_rest-api_index), standard APIs ([CMIS](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_cmis_index)). If it comes from a third-party system, one of the questions will be "which metadata" are given right at the creation time.

!!! Tip
    **Related Documentation:**

    - [Choosing How to Import Data in the Nuxeo Platform](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_choosing-how-to-import-data-in-the-nuxeo-platform_index)
    - [How to Customize the Bulk Import Form](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-customize-the-bulk-import-form_index)
    - [JavaScript Client](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_javascript-client_index) & [Java](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_java-automation-client_index) Client


## Document Metadata and Types

The Nuxeo Platform and Nuxeo Studio provide great facilities for defining your data model, with all sorts of data types, including complex ones, and various edition components. Don't worry about thinking of everything from the start. This is clearly not a blocker issue as the repository allows to add new metadata for existing document types.

For that reason, we strongly advise you to keep only the strict minimum when starting your project. You have to be tough on stepping back and refusing all that looks like not vital. That's the best way to guarantee you'll go live quick, and quickly get the precious feedback from your users. And you won't frighten them with an over engineered system.

Implement different document types if you have different sets of metadata to handle, and different lifecycle states.

For metadata, we can split them among the following categories:

- **Search metadata**: The metadata that enable to search for the document in the repository. Focus on the taxonomies linked to the global business of your company/department and gather them in a common schema that you will use in the future when implementing other document management processes on your application. Don't focus too much on the specificities of the first process you choose to implement. You should not have more than two/three of those kind of metadata, usually edited via drop-down lists components.
- **Lifecycle management metadata**: Those metadata help you control the lifecycle of your document: when it was created, validated, by who, the nature of the document. This may have a direct impact on how the DMS (via rules and workflow engine) should process it, the review dates, etc.
- **Informational metadata**: This can be for instance all the authoring related metadata (who is the "real author" of the document, what are the constraints in the diffusion). As human nature is not metadata-filling friendly you need to be smart and try to leverage at best the context during the whole lifecycle of your document so as to fill metadata automatically. For instance you can use attributes of users who work on it, attributes of parent folders where the document was elaborated, etc.

Note that it is possible to extract some of the metadata automatically from a file using the [binary-metadata](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_binary-metadata_index) module.

!!! Tip
    **Related Documentation:**

    - [Repository Concepts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_repository-concepts_index)
    - [How to Define a Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-define-a-document-type_index)
    - [Several Document Types vs One Document Type with a Nature Metadata](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_several-document-types-vs-one-document-type-with-a-nature-metadata_index)
    - [Binary Metadata](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_binary-metadata_index)


## Finding the Documents

How will the user access documents? In the Nuxeo Platform you can configure some search screens (as many as you want) and also have some "presets" of searches.

You should definitely try to avoid letting the user have to configure himself the system. Think of how to use the dashboard, the faceted search capabilities, as well as the natural hierarchy, and the quick suggestion search.

You can go even deeper in tuning the search requests behavior, using Elasticsearch [hints](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_elasticsearch-hints-cheat-sheet_index).

!!! Tip
    **Related Documentation:**

    - [Indexing and Query](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_indexing-and-query_index)
    - [How to Configure a New Search Tab](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_indexing-and-query_index)
    - [How to Configure a Search Filter With Facets and Other Aggregates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_how-to-configure-a-search-filter-with-facets-and-other-aggregates_index)


## Business Logic Implementation

You have now defined and chosen the document management mandatory elements. To make the application your own, you now need to implement your own business logic to take into account your processes by adding buttons, workflows, transitions in the documents lifecycle, etc. [Automation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_automation_index) enables you to create complex business rules and logic from small operations and have them triggered by events and [user actions](https://docs.hyland.com/access?ft:originId=nuxeo_studio_user-actions-categories_index), and workflows are built using a [visual graph](https://docs.hyland.com/access?ft:originId=nuxeo_studio_graph-tab_index).

!!! Tip
    **Related Documentation:**

    - [Workflow](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_workflow_index)
    - [Automation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_automation_index)
    - [Simple Workflow Example](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_simple-workflow-example_index)


## Architecture and Sizing

At some point in your project you need to decide about the architecture. Do you want to use a relational database (PostgreSQL, MySQL, etc.), a NoSQL database such as MongoDB, how are data persisted, do you need a cluster ?

!!! Tip
    **Related Documentation:**

    - [Persistence Architecture](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_persistence-architecture_index)
    - [Nuxeo Clustering Configuration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_nuxeo-clustering-configuration_index)
    - [Elasticsearch Setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_elasticsearch-setup_index)
