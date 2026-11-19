---
"ft:title": "LTS 2021.13 / LTS 2021-HF13"
"ft:originId": "nuxeo_nxdoc_2021_nuxeo-server-release-notes-2021-13_index"
---
<!-- source: nxdoc\2021\nuxeo-server-release-notes-2021-13\index.html -->

## What's New in LTS 2021.13 / LTS 2021-HF13

### Nuxeo Server

#### Core Storage

##### Bulk SetPropertiesAction - VersioningOption Parameter Does Not Take Effect When Versioning Service Is Extended via XML Extension

The versioning policy order lower than 10 is enforced.

&#8594; More on JIRA ticket [NXP-30700](https://jira.nuxeo.com/browse/NXP-30700)

##### Provide Options at nuxeo.conf Level to Tune Bulk Recompute Thumbnails

New options are configurable in nuxeo.conf for bulk action concurrency.

&#8594; More on JIRA ticket [NXP-30607](https://jira.nuxeo.com/browse/NXP-30607)

##### Remove the Assignment to the ZIP Extra Field to Produce Correct ZIP

The extra field setting can now be disabled when doing Nuxeo IO ZIP export.

&#8594; More on JIRA ticket [NXP-30713](https://jira.nuxeo.com/browse/NXP-30713)

##### Make MailMessageBlobHolder Depend on MailMessage Inheritance

MailMessageBlobHolder depends on MailMessage facet.

&#8594; More on JIRA ticket [NXP-30637](https://jira.nuxeo.com/browse/NXP-30637)

##### Offer a Configuration Option to Remove the Mobile App Banner Notification

A configuration parameter is added to remove the mobile app banner notification.

&#8594; More on JIRA ticket [NXP-28535](https://jira.nuxeo.com/browse/NXP-28535)

#### Packaging / Distribution / Installation

##### Upgrade Apache log4j to 2.16.0

Upgrade Apache log4j to 2.16.0

&#8594; More on JIRA ticket [NXP-30764](https://jira.nuxeo.com/browse/NXP-30764)

##### Upgrade Apache log4j to 2.15.0

Upgrade Apache log4j to 2.15.0

&#8594; More on JIRA ticket [NXP-30756](https://jira.nuxeo.com/browse/NXP-30756)

##### Add Support of SHA512 to PasswordHelper

Passwords can be encrypted by SHA-512 algorithm.

&#8594; More on JIRA ticket [NXP-30744](https://jira.nuxeo.com/browse/NXP-30744)

### Addons

#### Retention - Make the New S3 binary Manager Fully Compliant

The new S3 binary Manager is fully compliant with the retention addon

&#8594; More on JIRA ticket [NXP-30716](https://jira.nuxeo.com/browse/NXP-30716)

### Major Bug Fixes

#### Make GC Work Correctly When Bucket Versioning Is Enabled

The binary GC works correctly when bucket versioning is enabled.

&#8594; More on JIRA ticket [NXP-30743](https://jira.nuxeo.com/browse/NXP-30743)

#### Errors When Querying for Users and Groups

Page Providers on users and groups correctly serialize the response.

&#8594; More on JIRA ticket [NXP-30719](https://jira.nuxeo.com/browse/NXP-30719)

#### Improve Robustness of DBSSession.remove(String rootId) wrt Reference of Non-existent Proxies

A document can be removed when it's a target of a deleted proxy.

&#8594; More on JIRA ticket [NXP-30545](https://jira.nuxeo.com/browse/NXP-30545)

#### Rework Async Binary Metadata Process

The binary metadata synchronization can now work asynchronously.

&#8594; More on JIRA ticket [NXP-24760](https://jira.nuxeo.com/browse/NXP-24760)

### Learn More

[More information about released changes and fixed bugs](https://jira.nuxeo.com/secure/ReleaseNote.jspa?projectId=10011&version=21552) is available in our bug tracking tool.
