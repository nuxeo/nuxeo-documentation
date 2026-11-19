---
"ft:title": "Nuxeo Platform and Data Privacy"
"ft:originId": "nuxeo_nxdoc_2021_nuxeo-data-privacy_index"
---
<!-- source: nxdoc\2021\nuxeo-data-privacy\index.html -->

The Nuxeo Platform offers all the necessary capabilities to build an application that ensures the maximum level of compliance with user privacy and security regulations.

The European General Data Protection Regulation was the first one to go into action in 2019, redefining the entire landscape of how online user data is to be handled. New sets of regulations, like the California Consumer Privacy Act (CCPA), are going live: even if they apply to different regions, the main principles remains the same.

!!! Tip
    To get information about how Nuxeo, as a company, is ensuring its compliance with data protection requirements, please refer to the [corporate website](https://www.nuxeo.com/about/data-privacy/).


## Concept

The Nuxeo Platform, by itself, cannot ensure GDPR or CCPA compliance as the they are not about certifying any technical solution; it is about ensuring that the management of personally identifiable information (PII) are satisfying individual rights requirements, such as the right to access, the right to erasure, portability, etc.

Indeed, the main concerns are focused on the way personal data is used and stored, the ability to quickly respond to Subject Access Requests, the security controls in place to protect personal data integrity and confidentiality, etc.

## Managing Data Privacy Requirements with Nuxeo

### Right to Data Portability

> Individuals are free to either store the data for personal use or to transmit it to another data controller. <br>The data must be received “in a structured, commonly used and machine-readable format.”
>

The Nuxeo Platform offers several features that allow you to export documents natively. The export component should be chosen depending on your requirements.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Export Components</th>
<th>Implementation</th>
<th>Needs Configuration</th>
<th>Adapted for Folder Structure Export</th>
<th>Document Type and Property Value Export</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_exporting-documents_index">ZIP XML Export</a></td>
<td>Native</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_template-rendering-addon_index">Template Rendering</a></td>
<td>Addon</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-use-pdf-conversion-operations-with-studio_index">PDF Concatenation</a></td>
<td>Studio feature</td>
<td>Yes</td>
<td>No</td>
<td>No</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_nuxeo-drive_index">Nuxeo Drive</a></td>
<td>Addon</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-file-system-exporter_index">Nuxeo FS Exporter</a></td>
<td>Addon</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
</tr>
</tbody>
</table>

### Right of Access

> Individuals should obtain from the confirmation as to whether or not personal data concerning him or her are being processed, and, where that is the case, access to the personal data.
>

Thanks to the [Nuxeo Audit Service](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit_index) and the [Nuxeo Query Language](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nxql_index) (or NXQL), it is possible to identify:

- All the actions (download, search, edit, etc.) that were executed on a document
- The exact date of an action
- The version of the document in which an action was executed

The audit entries can be read from a document-context or from the Nuxeo Web UI Administration menu. New events can be created from Nuxeo Studio and therefore be tracked in the platform.

!!! Tip
    The Nuxeo Platform doesn’t identify or extract personal information located inside a document natively. To complete this use case, it is necessary to integrate external services like [Google Cloud Data Loss Prevention](https://cloud.google.com/dlp/) or [Amazon Macie](https://aws.amazon.com/macie/), for example.


### Right to Rectification

> The individuals should have the right to obtain without undue delay the rectification of inaccurate personal data concerning him or her.
>

Nuxeo allows you to bulk edit any document property by either building a custom form and operation with Nuxeo Studio or by creating your custom component based on [Nuxeo Stream](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-stream_index) for huge volumes.

### Right to Erasure / Right to be Forgotten

> The individuals should have the right to obtain the erasure of personal data concerning him or her without undue delay and the controller should have the obligation to erase personal data without undue delay.
>

With the proper [permissions](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_permissions_index), it is possible to delete a document unitary or several documents (from a folder view or a query). The deletion can be triggered by any other Nuxeo interface such as the REST API, CMIS or any [Nuxeo SDK Client](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_client-sdks_index).

As described in [Trash Service](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_trash-service_index) page, documents are first moved to the trash before being permanently deleted. The Nuxeo Platform removes the personal information references from the binary storage as well as from within the database.

When personally identifying information needs to be removed without deleting the whole document, [content redaction using Nuxeo Enhanced Viewer](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-use-content-redaction_index) can also be considered as an option.

!!! Tip
    Some personal information may be stored within the indexes. Cleaning the indexes requires specific ElasticSearch operations.


### Right to Object

> The individuals should have the right to object at any time to processing of personal data concerning him or her, including profiling based on those provisions.
>

You can create specific document properties to identify whether a document being used for a particular processing activity is following the best practice for this type of workflow. In addition to triggering automatic processes with listeners and scheduling jobs, you can alternatively use custom security policies to instantly restrict a specific user or group from accessing a document to.

### Privacy by Design

The term "Privacy by Design" refers to the data protection through technology design, in other words: apply privacy by design principles to applications, services and products when designing, developing, and testing.

Privacy by design concepts, applied to a Nuxeo-based application, require an understanding of the capabilities offered by the Nuxeo Platform. The following sections are particularly interesting to read:

- Best practices and recommendation on [Nuxeo Security](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_security-recommendations_index).
- Nuxeo data model: in particular, [document types](https://docs.hyland.com/access?ft:originId=nuxeo_studio_documents_index) and [schemas](https://docs.hyland.com/access?ft:originId=nuxeo_studio_schemas_index) concepts.
- How the [Nuxeo repository security](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nuxeo-security-system_index) is built

## Cookie Management

**Nuxeo JSF UI** uses a set of cookies which are used exclusively to manage authentication and redirections:

- `JSESSIONID`: Session ID for the web application to mantain the authentication alive
- `org.jboss.seam.core.TimeZone`
- `org.jboss.seam.core.Locale`
- `nuxeo.start.url.fragment`

**Nuxeo Web UI** uses a subset of the JSF set of of cookies.
