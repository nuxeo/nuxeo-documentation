---
"ft:title": "Share & Distribute"
"ft:originId": "nuxeo_nxdoc_2023_share-and-distribute_index"
---
<!-- source: nxdoc\2023\share-and-distribute\index.html -->

## Collections

Collections are a folder-like document in which you can classify existing documents. Documents are not actually copied or moved into the collection, which only holds a link to the document in its original location.

It enables you to create your own organization of the content without duplicating content and having the size of the content growing uncontrollably.

<!-- <img src="https://doc.nuxeo.com/assets/userdoc/2023/collections-web-ui/collections-tab-web-ui.png" alt="image" width="250"> -->

A collection can be shared with other users, it means [giving permissions](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_permissions_index) to specific users on the collection. Collections created in the default domain in a shared workspace or folder are automatically shared to all the workspace or folder's users, following the [rights inheritance principle](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_permissions_index).

Collections created in your personal workspace are private by default. You must grant the needed permissions on the collection if you want to share it. Granting permissions to a collection makes the collection available to users from their Home. The list of documents displayed inside the collection depends on the permissions of the user on each of the documents.

You can classify any type of document in a collection. You just need to have Read access to the document to be able to collect it. Collecting a document doesn't give you more permissions on the document: your permissions are the one defined on the original parent of the document.

## Renditions

Renditions are alternative representations of a document, or its content such as:

- A PDF representation of office files
- A watermarked image
- A resized video
- An XML export of the document
- ...

In the Nuxeo Platform, renditions are used for exports. Users can export documents on their computer one at a time or an entire workspace, folder or section.

Read the [Renditions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_renditions_index) page for more information.

## Watermarks

A watermark is an image, or a text, that is placed on an asset, so that the original file is not completely visible anymore. Watermarking are particularly useful in marking assets for review, ensuring that assets which aren’t approved or properly licensed don’t end up improperly distributed or incorporated into other works.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/share-and-distribute/watermark_video.png" alt="image" width="550"> -->

Nuxeo Platform gives access to a huge number of [watermarking operations](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_digital-asset-management-dam_index), which can be applied on office documents, images and even videos. These operations can be accessible either from the user interface or programmatically.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/share-and-distribute/dam_operation_watermark.png" alt="image" width="300"> -->

## Publish assets

DAM platforms are designed to organize valuable media files such as logos, presentations or other brand assets. These assets are meant to be published in any web application. For example, a company may want to embed an image or a video stored in the DAM platform to stream it in an article. More generally, the goal is to deliver content into digital publication channels to improve the user experience.

Nuxeo provides an extensive [REST API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_rest-api_index) to deliver any asset stored in the repository. Thanks to [document enrichers](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_content-enrichers_index), you can access directly a thumbnail view of your high resolution picture in a single call. In addition, Nuxeo Platform can easily export any content on any storage unit, either on local servers or in the cloud (on S3 for example). Another alternative to publish assets (without authentication) would be to use our [Easyshare addon](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_easyshare_index) so that anyone can view and download a list of assets in a minute.

## Security and access

Document security is a high concern for any company using a DAM application. Compliance requirements for certain assets can be quite complex depending on the type of documents and your business logic. Nuxeo provides a granular security model to ensure the assets follow the corporate security policy and track any event. Here is a list of the main security features available in the platform:

- [Instant share](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_permissions_index) allows you to share documents and folders with people that don't usually have access to the application, using their email.
- [The Nuxeo Security Policy Service](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_security-policy-service_index) implements a custom security logic based on the asset properties: A document tagged as "Confidential" should be accessible only to a particular list of users for example.
- [Audits](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_audit_index) list all the events linked to any content, from its creation. The Nuxeo Platform audits by default an important number of event (document creation, modification, updates on security access, deletion, authentication...). They are customizable and some particular events can be audit to the regular Nuxeo audit track.
- [Binary encryption](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_implementing-encryption_index) can be implemented at a lower level with AES encryption or S3 encryption.

## Intellectual Property

DAM companies need to control their intellectual property (or IP) and run their document control function in a highly efficient manner. Nuxeo Platform handles IP thanks to its powerful workflow engine to control the review and approval. IP can also be managed by watermark operation, it is really useful in protecting copyright because they help to prove the origin of a digital asset, and discourage the creation of illegal digital asset copies. Finally, you can also create a specific schema to store copyrights or any IP information.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/share-and-distribute/dam_ip.png" alt="image" width="600"> -->
