---
"ft:title": "Group Fetch Properties"
"ft:originId": "nuxeo_rest-api_1_group-fetch-properties_index"
---
<!-- source: rest-api\1\group-fetch-properties\index.html -->

## memberUsers

Add the group member user ids when fetching a group.

**Example**

```
GET https://NUXEO_SERVER/nuxeo/api/v1/group/GROUP_ID
fetch.group: memberUsers
```

## memberGroups

Add the group member group ids when fetching a group.

**Example**

```
GET https://NUXEO_SERVER/nuxeo/api/v1/group/GROUP_ID
fetch.group: memberGroups
```

## parentGroups

Add the group parent group ids when fetching a group.

**Example**

```
GET https://NUXEO_SERVER/nuxeo/api/v1/group/GROUP_ID
fetch.group: parentGroups
```
