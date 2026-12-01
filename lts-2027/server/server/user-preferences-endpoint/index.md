---
"ft:title": "User Preferences Endpoint"
"ft:originId": "nuxeo_nxdoc_user-preferences-endpoint_index"
---
<!-- source: nxdoc\user-preferences-endpoint\index.html -->

The User Preferences Endpoint allows to manage the current user's preferences. It is available since `2025.16`.

## Global User Preferences

### Create / Update a User Preference

Request

```
PUT http://NUXEO_SERVER/nuxeo/api/v1/me/preferences/foo -d "bar"
```

Response

```
{
  "entity-type": "userPreference",
  "key": "foo",
  "value": "bar"
}
```

### Get all User Preferences

Request

```
GET http://NUXEO_SERVER/nuxeo/api/v1/me/preferences
```

Response

```
{
  "entity-type": "userPreferences",
  "preferences": {
    "foo": "bar",
    "anotherKey": "anotherValue"
  }
}
```

### Get a single User Preference

Request

```
GET http://NUXEO_SERVER/nuxeo/api/v1/me/preferences/foo
```

Response

```
{
  "entity-type": "userPreference",
  "key": "foo",
  "value": "bar"
}
```

### Delete a single User Preference

Request

```
DELETE http://NUXEO_SERVER/nuxeo/api/v1/me/preferences/foo
```

## Document User Preferences

The **@preferences** [Document Adapter](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_rest-api-web-adapters_index) allows to manage per-document user preferences.

### Create / Update document preferences

Request

```
PUT http://NUXEO_SERVER/nuxeo/api/v1/path/{pathOfTheDoc}/@preferences
```

```
{
  "entity-type": "userPreferences",
  "preferences": {
    "key1": "value1",
    "key2": "value2"
  }
}
```

### Get all document preferences

Request

```
GET http://NUXEO_SERVER/nuxeo/api/v1/path/{pathOfTheDoc}/@preferences
```

### Get a single document preference

Request

```
GET http://NUXEO_SERVER/nuxeo/api/v1/path/{pathOfTheDoc}/@preferences/{preferenceKey}
```

### Remove a single document preference

Request

```
DELETE http://NUXEO_SERVER/nuxeo/api/v1/path/{pathOfTheDoc}/@preferences/{preferenceKey}
```

### Delete all document preferences

Request

```
DELETE http://NUXEO_SERVER/nuxeo/api/v1/path/{pathOfTheDoc}/@preferences
```

## Configuration

The following nuxeo configuration properties are available:

- **nuxeo.user.preferences.max** defines the maximum number of preferences per user; the default is `2000`
- **nuxeo.user.preferences.sanitizeValues.enabled** defines whether HTML sanitization is performed on preference values before persisting them; the default is `true`
