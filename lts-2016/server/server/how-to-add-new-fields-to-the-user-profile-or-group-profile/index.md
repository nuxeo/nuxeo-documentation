---
"ft:title": "How to Add New Fields to the User Profile or Group Profile"
"ft:originId": "nuxeo_nxdoc_810_how-to-add-new-fields-to-the-user-profile-or-group-profile_index"
---
<!-- source: nxdoc\810\how-to-add-new-fields-to-the-user-profile-or-group-profile\index.html -->

Users and groups profile are defined by schemas. The default user schema is:

```
<?xml version="1.0"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
    xmlns:nxs="http://www.nuxeo.org/ecm/schemas/user"
    targetNamespace="http://www.nuxeo.org/ecm/schemas/user">

  <xs:include schemaLocation="base.xsd" />

  <xs:element name="username" type="xs:string" />
  <xs:element name="password" type="xs:string" />
  <xs:element name="email" type="xs:string" />
  <xs:element name="firstName" type="xs:string" />
  <xs:element name="lastName" type="xs:string" />
  <xs:element name="company" type="xs:string" />

  <xs:element name="petName" type="xs:string" />

  <!-- inverse reference -->
  <xs:element name="groups" type="nxs:stringList" />

</xs:schema>
```

It is displayed in the Nuxeo Platform like this:

<img src="../images/user_profile.png" alt="image" width="600">

If you want to add more fields than the default ones on the user profile, you can simply override the definition of the schema `user` (in a Studio project or in an XML component in `nxserver/config`).

```
<extension point="schema" target="org.nuxeo.ecm.core.schema.TypeService">
    <<!-- override default user schema -->
    <schema name="user" override="true" src="schemas/my_custom_user_schema.xsd"/>
</extension>
```

Note that you can contribute a new [schema with Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_schemas_index). The default one is:

As you see, you should not forget the inverse reference field.

You then have to update the forms used for editing the user profile (to be documented).

It works the same for the `group` schema, and you have to make sure to have some mandatory fields available for references and inverse references for the group hierarchy. See default one:

```
<?xml version="1.0"?>

<xs:schema targetNamespace="http://www.nuxeo.org/ecm/schemas/group"
  xmlns:xs="http://www.w3.org/2001/XMLSchema"
  xmlns:nxs="http://www.nuxeo.org/ecm/schemas/group">

  <xs:include schemaLocation="base.xsd" />

  <xs:element name="groupname" type="xs:string" />
  <xs:element name="grouplabel" type="xs:string" />
  <xs:element name="description" type="xs:string" />

  <!-- references -->
  <xs:element name="members" type="nxs:stringList" />
  <xs:element name="subGroups" type="nxs:stringList" />

  <!-- inverse reference -->
  <xs:element name="parentGroups" type="nxs:stringList" />

</xs:schema>
```

That can be contributed with the following extension:

```
 <extension target="org.nuxeo.ecm.core.schema.TypeService" point="schema">
  <schema name="group" src="directoryschema/group.xsd"/>
</extension>
```

**Related How-tos**

- [How to Add Custom LDAP Fields to the UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-add-custom-ldap-fields-to-the-ui_index)
- [How to Configure a Multidirectory for Users and Groups](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-configure-a-multidirectory-for-users-and-groups_index)
- [How-to Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-index_index)

**Related Documentation**

- [Authentication and User Management](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_authentication-and-user-management_index)
- Managing Users and Groups
