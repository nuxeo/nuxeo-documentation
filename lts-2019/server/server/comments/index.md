---
"ft:title": "Comments / Annotations"
"ft:originId": "nuxeo_nxdoc_1010_comments_index"
---
<!-- source: nxdoc\1010\comments\index.html -->

You can comment any kind of documents, even a comment can be commented (for replies). Annotations work in a same way as annotations are just specialized comments.

Comments (and so annotations) are linked to a specific document (their parent). Annotations are also linked to one of document's blob.

## Core Implementation

### Definitions

Comments in Nuxeo are stored as regular documents of type `Comment`.<br> Comments hold:

- parent id (legacy purpose)
- ancestor ids (legacy purpose)
- author
- text
- creation date
- modification date

[`Comment`](http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/comment/api/Comment.html) interface has been created to handle comments in Nuxeo. The interface is used as based type in comment service and also defines how comments are serialized in JSON in order to use them with the REST API.

Annotations are stored as regular document of type `Annotation` which inherit from `Comment`. They hold in addition of comments:

- blob xpath

Like comments, annotations have the [`Annotation`](http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/comment/api/Annotation.html) interface to use them.

Comments and annotations can have the facet `ExternalEntity`. When they have this facet, it can hold in addition:

- external entity id
- external entity
- external entity origin<br> With this facet, it is possible to handle external content such as annotations made in [Nuxeo Enhanced Viewer](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeo-enhanced-viewer_index) for instance.

### Current Implementation - TreeCommentManager

#### Storage

Comments and annotations are stored as a tree structure in a folderish document of type `CommentRoot` which is located right under the commented document. Comments are *special children* which means they are not copied with the commented document during copy operations but they are snapshotted when the document is checked in.<br> Please note comments are not restored when a version of the commented document is checked out.

#### Permissions

Comments and annotations rely on the [`ACL`](https://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/core/api/security/ACL.html) security model present in Nuxeo. ACLs are automatically inherited by default in `Nuxeo`. So for example, if a user has read access to a document, he also has read access to its children.

By consequence, people who have access to a commented document have read access to its comments and people who create comments and annotations, can edit them as they have write access on them.

#### Events

All events share the same event context. It contains:

- the parent document in `parentComment` which may be a comment or the commented document
- the comment in `comment_document`
- the comment text in `comment`
- the category `commentCategory` in `category`

A `commentAdded` event is fired when creating a comment or annotation.

A `commentUpdated` event is fired when updating a comment or annotation.

A `commentRemoved` event is fired when deleting a comment or annotation.

#### Auto Subscription

When a first comment is added to a document, the document creator is subscribed automatically to the `commentAdded` event on his document(s).

When writing his first comment, a comment author is subscribed automatically to the `commentAdded` event on the commented document.

Once a user unsubscribes from a document, he won't be auto subscribed again to this document.<br> Auto subscription is turned on by default. It can be turned off by contributing like so:

```
<?xml version="1.0" encoding="UTF-8"?>
<component name="org.nuxeo.ecm.platform.comment.service.notification.custom">
  <require>org.nuxeo.ecm.platform.comment.service.notification</require>
  <extension target="org.nuxeo.runtime.ConfigurationService" point="configuration">
    <property name="org.nuxeo.ecm.platform.comment.service.notification.autosubscribe">false</property>
  </extension>
</component>
```

### Legacy Implementation - PropertyCommentManager

#### Storage

Comments and annotations are stored in a `Comments` hidden folder under the domain of commented document. If there's no domain, folder is placed under the root.

#### Permissions

Comments and annotations shared the same permission model. Their permissions are deduced from the higher parent permission (ie: commented or annotated document):

- Read permission on higher document grants read access on its comments and annotations
- Read permission on higher document grants create comment and create annotation on higher document and its comments or annotations
- Being creator of comment or annotation or being administrator grants update on related comment or annotation
- Being creator of comment or annotation, being administrator or having Manage Everything on higher document grants delete on related comment or annotation

#### Events

All events shared the same event context. It contains:

- the parent document in `parentComment`
- the commented document in `comment_document`
- the comment text in `comment`
- the category `commentCategory` in `category`

A `commentAdded` event is fired when creating a comment or annotation.

A `commentUpdated` event is fired when updating a comment or annotation.

A `commentRemoved` event is fired when deleting a comment or annotation.

## Usage

### Java API

Nuxeo provides basic implementation of `Comment` and `Annotation` interfaces: [`CommentImpl`](http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/comment/api/CommentImpl.html) and [`AnnotationImpl`](http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/comment/api/AnnotationImpl.html).

With help of `Framework#getService`, you can get the [`CommentManager`](http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/comment/api/CommentManager.html) or [`AnnotationService`](http://community.nuxeo.com/api/nuxeo/latest/javadoc/org/nuxeo/ecm/platform/comment/api/AnnotationService.html) to perform get / create / update / delete operations.

```
Comment comment = new CommentImpl();
comment.setParentId("PARENT_ID");
comment.setAuthor("Administrator");
comment.setText("A comment!")
comment.setCreationDate(Instant.now());
comment.setModificationDate(Instant.now());

CommentManager service = Framework.getService(CommentManager.class);
comment = service.createComment(coreSession, comment);
comment = service.getComment(coreSession, comment.getId());
comment.setText("New text");
service.updateComment(coreSession, comment.getId(), comment);
service.deleteComment(coreSession, comment.getId());

List<Comment> comments = service.getComments(coreSession, "PARENT_ID");
```

```
Annotation annotation = new AnnotationImpl();
annotation.setParentId("PARENT_ID");
annotation.setXpath("file:content");
annotation.setAuthor("Administrator");
annotation.setCreationDate(Instant.now());
annotation.setModificationDate(Instant.now());

AnnotationService service = Framework.getService(AnnotationService.class);
annotation = service.createAnnotation(coreSession, annotation);
annotation = service.getAnnotation(coreSession, annotation.getId());
annotation.setText("New text");
service.updateAnnotation(coreSession, annotation.getId(), annotation);
service.deleteAnnotation(coreSession, annotation.getId());

List<Annotation> annotations = service.getAnnotations(coreSession, "PARENT_ID", "file:content");
```

### REST API

Nuxeo provides two web adapters to access comment and annotation services through REST. They are listed on the [web adapter page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_rest-api-web-adapters_index).

#### JSON Entity Format

Comments are serialized as below:

```
{
  "entity-type": "comment",
  "id": "00000000-0000-0000-0000-000000000000", // comment id
  "parentId": "00000000-0000-0000-0000-000000000000", // commented document model id
  "ancestorIds": [ // all document ids until higher parent
    "00000000-0000-0000-0000-000000000000",
    "00000000-0000-0000-0000-000000000000"
  ],
  "author": "Joe",
  "text": "A comment example",
  "creationdDate": "1970-01-01T00:00:00Z",
  "modificationDate": "1970-01-01T00:00:00Z",
  "entityId": "...", // the entity id in external system (present when comment is created from another system)
  "origin": "...", // the entity origin (present when comment is created from another system)
  "entity": "...", // the serialized external entity (present when comment is created from another system)
  "numberOfReplies": 0, // present when fetch.comment contains repliesSummary
  "lastReplyDate": "1970-01-01T00:00:00Z" // present when fetch.comment contains repliesSummary
}
```

Annotations are serialized as below:

```
{
  "entity-type": "annotation",
  "id": "00000000-0000-0000-0000-000000000000", // annotation id
  "parentId": "00000000-0000-0000-0000-000000000000", // annotated document model id
  "ancestorIds": [ // all document ids until higher parent
    "00000000-0000-0000-0000-000000000000",
    "00000000-0000-0000-0000-000000000000"
  ],
  "xpath": "file:content",
  "author": "Joe",
  "text": "A comment example",
  "creationdDate": "1970-01-01T00:00:00Z",
  "modificationDate": "1970-01-01T00:00:00Z",
  "entityId": "...", // the entity id in external system (present when annotation is created from another system)
  "origin": "...", // the entity origin (present when annotation is created from another system)
  "entity": "..." // the serialized external entity (present when annotation is created from another system)
}
```

#### Endpoints

As both comment and annotation endpoints are provided as web adapters, path in tables below are relative to a document (the commented or annotated one), for instance: `/nuxeo/api/v1/id/{docId}`.

Check [Document Resources Endpoint](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_document-resources-endpoints_index) for more information about available document endpoints.

Comments:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Description</th>
<th>HTTP Method</th>
<th>Path</th>
<th>Request Body</th>
<th>Response</th>
</tr>
</thead>
<tbody>
<tr>
<td>Create a comment on document</td>
<td>POST</td>
<td><code>/@comment</code></td>
<td>Comment</td>
<td>Created comment</td>
</tr>
<tr>
<td>Fetch comments of document</td>
<td>GET</td>
<td><code>/@comment?pageSize=10&amp;currentPageIndex=0</code></td>
<td>/</td>
<td>Partial list of comment</td>
</tr>
<tr>
<td>Fetch a comment</td>
<td>GET</td>
<td><code>/@comment/{commentId}</code></td>
<td>/</td>
<td>Comment with commentId</td>
</tr>
<tr>
<td>Fetch a comment by its external entity id</td>
<td>GET</td>
<td><code>/@comment/external/{entityId}</code></td>
<td>/</td>
<td>External comment with entityId</td>
</tr>
<tr>
<td>Update a comment</td>
<td>PUT</td>
<td><code>/@comment/{commentId}</code></td>
<td>Comment with updates</td>
<td>Updated comment</td>
</tr>
<tr>
<td>Update a comment by its external entity id</td>
<td>PUT</td>
<td><code>/@comment/external/{entityId}</code></td>
<td>Comment with updates</td>
<td>Updated external comment</td>
</tr>
<tr>
<td>Delete a comment</td>
<td>DELETE</td>
<td><code>/@comment/{commentId}</code></td>
<td>/</td>
<td>/</td>
</tr>
<tr>
<td>Delete a comment by its external entity id</td>
<td>DELETE</td>
<td><code>/@comment/external/{entityId}</code></td>
<td>/</td>
<td>/</td>
</tr>
</tbody>
</table>

Annotations:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Description</th>
<th>HTTP Method</th>
<th>Path</th>
<th>Request Body</th>
<th>Response</th>
</tr>
</thead>
<tbody>
<tr>
<td>Create an annotation on document</td>
<td>POST</td>
<td><code>/@annotation</code></td>
<td>Annotation</td>
<td>Created annotation</td>
</tr>
<tr>
<td>Fetch annotations of document</td>
<td>GET</td>
<td><code>/@annotation?xpath=file:content</code></td>
<td>/</td>
<td>Annotation of specified blob</td>
</tr>
<tr>
<td>Fetch replies of annotations</td>
<td>GET</td>
<td><code>/@annotation/comments?annotationIds=...&amp;annotationIds=...</code></td>
<td>/</td>
<td>List of replies</td>
</tr>
<tr>
<td>Fetch replies of annotations</td>
<td>POST</td>
<td><code>/@annotation/comments</code></td>
<td>Array of annotation ids</td>
<td>List of replies</td>
</tr>
<tr>
<td>Fetch an annotation</td>
<td>GET</td>
<td><code>/@annotation/{annotationId}</code></td>
<td>/</td>
<td>Annotation with annotationId</td>
</tr>
<tr>
<td>Fetch an annotation by its external entity id</td>
<td>GET</td>
<td><code>/@annotation/external/{entityId}</code></td>
<td>/</td>
<td>External annotation with entityId</td>
</tr>
<tr>
<td>Update an annotation</td>
<td>PUT</td>
<td><code>/@annotation/{annotationId}</code></td>
<td>Annotation with updates</td>
<td>Updated annotation</td>
</tr>
<tr>
<td>Update an annotation by its external entity id</td>
<td>PUT</td>
<td><code>/@annotation/external/{entityId}</code></td>
<td>Annotation with updates</td>
<td>Updated external annotation</td>
</tr>
<tr>
<td>Delete an annotation</td>
<td>DELETE</td>
<td><code>/@annotation/{annotationId}</code></td>
<td>/</td>
<td>/</td>
</tr>
<tr>
<td>Delete an annotation by its external entity id</td>
<td>DELETE</td>
<td><code>/@annotation/external/{entityId}</code></td>
<td>/</td>
<td>/</td>
</tr>
</tbody>
</table>
