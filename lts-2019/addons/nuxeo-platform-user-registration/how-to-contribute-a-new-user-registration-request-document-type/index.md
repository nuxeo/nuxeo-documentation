---
"ft:title": "How to Contribute a New \"User Registration Request\" Document Type"
"ft:originId": "nuxeo_nxdoc_1010_how-to-contribute-a-new-user-registration-request-document-type_index"
---
<!-- source: nxdoc\1010\how-to-contribute-a-new-user-registration-request-document-type\index.html -->

If you want to define other request metadata that should be filled in when inviting users to a workspace, you need to contribute a new user registration document type to the [Nuxeo Platform User Registration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeo-platform-user-registration_index) add-on. This can be done [using an XML contribution](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-contribute-to-an-extension_index).

## Pre requisites

You have already defined a new user registration document type as described in [HOWTO: Define a Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-define-a-document-type_index) with the following items and values:

- A new schema `custom-userinfo` that must have at least the following attributes:

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>Attribute Name</th>
    <th>Type</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td><code>login</code></td>
    <td><code>string</code></td>
    </tr>
    <tr>
    <td><code>firstName</code></td>
    <td><code>string</code></td>
    </tr>
    <tr>
    <td><code>lastName</code></td>
    <td><code>string</code></td>
    </tr>
    <tr>
    <td><code>company</code></td>
    <td><code>string</code></td>
    </tr>
    <tr>
    <td><code>email</code></td>
    <td><code>string</code></td>
    </tr>
    <tr>
    <td><code>groups</code><br></td>
    <td><code>string, Multi-Valued</code></td>
    </tr>
    </tbody>
    </table>

- The schema `registration`, added in **Settings** > **Registries** > **Document Schemas**:

        {
          schemas: {
            registration: {
              @prefix: "registration",
              validationMethod: "string",
              copyTo: "string",
              comment: "string",
              accepted: "boolean"
            }
          }
        }

    The `registration` schema is required to add other fields used by the user registration feature.

- A Document type name `MyCustomUserRegistration`, with both schemas `custom-userinfo` and `registration`.

## Step 1: Adding a Reference to Your Component Which Defines Your Document Type

Nested the `component` tag of your XML contribution file, add first a `require` tag to reference your document type definition

```
 <require>studio.extensions.my-studio-project</require>
```

## Step 2: Contributing Your Document Type to the User Registration Configuration

Use the extension point `configuration` to register your new document type, schema and fields in the user registration service.

```
<extension target="org.nuxeo.ecm.user.registration.UserRegistrationService"
    point="configuration">
    <configuration merge="true">
        <requestDocType>MyCustomUserRegistration</requestDocType>
        <userInfo>
          <schemaName>custom-userinfo</schemaName>
          <usernameField>custom-userinfo:login</usernameField>
          <emailField>custom-userinfo:email</emailField>
          <firstnameField>custom-userinfo:firstName</firstnameField>
          <lastnameField>custom-userinfo:lastName</lastnameField>
          <groupsField>custom-userinfo:groups</groupsField>
          <companyField>custom-userinfo:company</companyField>
        </userInfo>
    </configuration>
</extension>
```

You're done. All default FreeMarker templates will use dynamically your fields, so you don't have to contribute new templates.

**Related How-Tos**

- [HOWTO: Contribute to an Extension](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-contribute-to-an-extension_index)
- [HOWTO: Define a Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-define-a-document-type_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-index_index)

**Related Documentation**

- [Nuxeo Platform User Registration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeo-platform-user-registration_index)
- [Documents](https://docs.hyland.com/access?ft:originId=nuxeo_studio_documents_index) (Nuxeo Studio)
- [Schemas](https://docs.hyland.com/access?ft:originId=nuxeo_studio_schemas_index) (Nuxeo Studio)
