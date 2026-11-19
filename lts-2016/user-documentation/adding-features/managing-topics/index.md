---
"ft:title": "Managing Topics"
"ft:originId": "nuxeo_userdoc_810_managing-topics_index"
---
<!-- source: userdoc\810\managing-topics\index.html -->

!!! Note
    This addon is deprecated since Nuxeo Platform LTS 2016.


A topic can be moderated, that is to say that the content needs to be approved in order to be available to forum readers.

- In a topic without moderation, the content is available without preliminary approval.
- In a moderated topic, the content needs to be approved by a moderator to be visible for users.

!!! Tip
    You are automatically added as a moderator if you create a moderated topic.


## Adding a Topic

**To add a new topic in a forum:**

1. In the **Forum** tab of the forum, click on the **New Topic** button.
2. Type the topic's title and optionally add a description.
3. Select if the topic is moderated or not. If yes, search and select the moderators.
4. Click on the **Create** button. The **Topic** tab of the topic is displayed, with the form to add a first comment on the topic.

    <img src="../images/topic-created.png" alt="image" width="650">


The list of the topics available in a forum is displayed in a table in the **Forum** tab.

<img src="../images/forum-topics-list.png" alt="image" width="650">

## Moderating a Topic

When a user creates a topic, he or she decides if the topic is moderated or not. Moderation is a process that makes comments available to moderators only when they are created, until they approve or reject the pending comments. Approval is thus mandatory to make comments available for other forum users.

When a user creates a moderated topic, he appoints users to manage comments on the topic. Only these moderators can approve or reject pending comments.

Moderators can see if there are comments pending in the forum tab. The number of comments waiting for approval is indicated for each topic of the forum. They also have a moderation task displayed in their [dashboard](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_810_browsing-content_index), in their My tasks gadget.

<img src="../images/forum-content-table.png" alt="image" width="650">

### Approving a Comment

Approving a comment means to publish it in the thread and make it available for all forum users.

**To approve a comment:**

1. Open the topic that has pending comments. The pending comments have the status "Waiting for approval".

    <img src="../images/forum-moderation-comment-waiting.png" alt="image" width="650">

2. Click on the **Approve** link in the top right corner of the pending comment. The comment's status is "Published". It is now available to all forum readers.

    <img src="../images/forum-moderation-comment-approved.png" alt="image" width="650">


### Rejecting a Comment

Rejecting a comment means that you make the comment permanently unavailable for forum users.

**To reject a comment:**

1. Open the topic that has pending comments. The pending comments have the status "Waiting for approval".

    <img src="../images/forum-moderation-comment-waiting2.png" alt="image" width="650">

2. Click on the **Reject** link in the top right corner of the pending comment. The comment's status is "Rejected". It is now permanently unavailable.

    <img src="../images/forum-moderation-comment-rejected.png" alt="image" width="650">


## Deleting a Comment

Only the comment's author and the topic moderators can delete comments.

**To delete a comment in a topic:**

1. Open the topic.
2. Click on the **Delete** link located in the top right corner of the comment to delete. The comment is immediately and permanently deleted.

## Deleting a Topic

Deleting a topic means deleting its content as well.

When you delete a topic, it is definitively erased from the application.

**To delete a topic:**

1. In the **Forum** tab of the forum, select the topic you want to delete by checking the corresponding box.
2. Click on the **Delete** button. A confirmation window pops up.
3. Click on the **OK** button. The topic is moved to the forum's trash. Users can then restore the topic into the forum or erase it the same way as a document in a workspace.

**Related Documentation**

- [Participating to a Topic](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_810_participating-to-a-topic_index)
- [Nuxeo Forum](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_810_forums_index)
