---
"ft:title": "Authentication and User Management"
"ft:originId": "nuxeo_nxdoc_2023_authentication-and-user-management_index"
---
<!-- source: nxdoc\2023\authentication-and-user-management\index.html -->

## Functional Overview

### Default Authentication Mode - Login Page

By default, users get authenticated on the Nuxeo Platform by filling in their username / password on the login page. That information is checked against the one stored in the database, or transmitted to the configured identity provider. If the username or the password is invalid, a message is sent to the user. Default password of user `Administrator` is `Administrator`, if you didn't change anything. Password of each user can be changed either by the user themself, or by the administrators in the Admin Center. The password complexity is checked against a regex that can be changed.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/authentication-and-user-management/Screen Shot 2015-09-21 at 13.53.42.png" alt="image" width="600"> -->

### Other Authentication Protocols

The login page is not the only way to authenticate a user against the Nuxeo Platform. Some other protocols can be used, sometimes requiring to install an additional module (see related pages):

- [Basic Authentication](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_using-basic-http-authentication_index) (built-in)
- Token Authentication (Nuxeo Platform proprietary) (built-in)
- [OAuth 2](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_using-oauth2_index) (built-in)
- [SAML 2.0](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_saml-20-authentication_index) (addon)
- [Two-Factor](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-duoweb-two-factor-authentication_index), with SMS for instance (addon)
- Trusted (for instance requests coming from a given IP address do not need to go through authentication) (built-in)
- [OpenID](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_using-openid-oauth2-in-login-screen_index) (addon)
- [Kerberos](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_kerberos-authentication_index) (built-in)
- [CAS / CAS 2.0](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_using-cas2-authentication_index) (built-in)
- NTLM (built-in)
- Redirecting to a remote identity management solution then having the authenticated user be redirected to the Nuxeo Platform (SSO servers, OpenID, Portals, ...) (built-in or addon, depending on the case).

Thanks to the pluggability of the authentication layer (see the [Authentication Chain Principles](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_authentication-chain-principles_index), it is easy to write a custom authentication protocol when necessary.

### Compatible IdM Solutions

The default configuration checks identity against an SQL or [DBS](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_dbs_index) based directory. By configuration and addition of some modules, and following the above list of supported protocols, the Nuxeo Platform can be integrated with various identity providers:

- [LDAP](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_using-a-ldap-directory_index)
- [Active Directory](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_using-a-ldap-directory_index)
- [OpenID compatible web platforms](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_using-openid-oauth2-in-login-screen_index): Google, Twitter, Facebook, GitHub, ...
- [SAML compatible identity management solutions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_saml-20-authentication_index), on premise or SAAS, such as OneLogin, ClearTrust, ...
- [Kerberos compatible identity providers](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_kerberos-authentication_index)
- [Shibboleth](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_shibboleth-authentication_index) (Federated Identity Management)
- [SSO Server](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_using-sso-portals_index) (ex: CAS Server, Site Minder)

### Unauthenticated Access

#### Anonymous User

A configuration allows to have the user automatically logged in as an anonymous user, for which some specific permissions have been set. The name of that user is configurable, and allows to simulate an "unauthenticated" access to the Nuxeo Platform. The users having the `Everything` permission on a repository can reference that anonymous user as any other user and declare some folders and documents accessible to everybody.

See the page [Anonymous Authentication](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_using-anonymous-authentication_index).

#### Unauthenticated URLs

It is also possible to [define a list of URL patterns](http://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewExtensionPoint/org.nuxeo.ecm.platform.ui.web.auth.service.PluggableAuthenticationService--openUrl) for which no authentication is required (so not using the anonymous user either). That way you can say that a specific website generated by the platform is available without authentication while the other pages served by the platform redirect the user to the login page. When browsing those URLs, no `Principal` object is created, which means no access to the repository can be done.

### User and Groups Provisioning

#### Storage Options for Users and Groups

The `UserManager` is the component in charge of managing users and groups. The default implementation stores them in the Nuxeo Platform via the "directory" abstraction: one directory for users and one for groups.

Directories can use either:

- An SQL implementation (thus storing users and groups on the underlying RDBMS).
- A [DBS](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_dbs_index) implementation.
- An LDAP implementation.
- A Nuxeo Platform repository implementation (Users and Groups are then "documents") (not production-ready).
- A custom implementation for calling remote web services can also be used.

It is possible to reference a meta-directory that would be the result of the merge of several directories, a mix of different implementations (LDAP, SQL...) and different hosts. For instance, part of the users can be handled in the corporate LDAP server, and part in the Nuxeo Platform database. This situation is referenced as [Multidirectory](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-configure-a-multidirectory-for-users-and-groups_index) in the documentation.

#### Features Available Around Users and Groups Management

When users are dealt with through the directory abstraction (so 90% of the cases), the Nuxeo Platform provides user interfaces (and REST APIs) for handling:

- User CRUD by administrators.
- User password management by administrators.
- Group CRUD and assignment by administrators (including management of sub-groups).
- User profile management by the user.
- Password management by the user.
- User and group search (for filling in a metadata, assigning an ACL, selecting a specific user in a search filter,...).
- [Nuxeo Platform User Registration](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-platform-user-registration_index): a Nuxeo addon that adds to the default Nuxeo Platform UI and services for inviting by email an external user.

For more information, please see [Managing Users and Groups](https://docs.hyland.com/access?ft:originId=nuxeo_userdoc_2023_administration_index).

#### Virtual Users

It is also possible to declare a set of "virtual" users that are defined in the application although they don't exist in the user directory the Nuxeo instance is plugged to.

### User Profile

A set of properties is stored by default for any user in the Nuxeo Platform:

- Username
- First name
- Last name
- Company
- Email

Those properties can come from the IdM the Nuxeo Platform is integrated to. To extend the list of available fields for a user, see the page [How to Add New Fields to The User Profile or Group Profile](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-add-new-fields-to-the-user-profile-or-group-profile_index).

## Authentication Chain Configuration

You may want to use other authentication protocols and / or identity providers than LDAP/Active Directory. Most of the time, an "authentication plugin" has to be configured. The Nuxeo Platform provides some by default, but you sometimes have to install a specific addon.

**In any case**, you have to configure the "authentication chain", see the [Authentication Chain Principles](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_authentication-chain-principles_index)

[Contribute an XML extension](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-contribute-to-an-extension_index) from the following content. Adapt the `authenticationChain` element content with the list of plugins you want to use.

```
  <extension
    target="org.nuxeo.ecm.platform.ui.web.auth.service.PluggableAuthenticationService"
    point="chain">
    <authenticationChain>
      <plugins>
        <plugin>BASIC_AUTH</plugin>
        <plugin>ANONYMOUS_AUTH</plugin>
        <plugin>THE_PLUGIN_I_WANT_TO_USE</plugin>
      </plugins>
    </authenticationChain>
  </extension>
```

The Nuxeo Platform will use the plugins in the order they are chained up until one is successful. The first goal for each plugin is to retrieve an identity with the `handleRetrieveIdentity` method. If no identity is found, the plugin calls the `handleLoginPrompt` method.

## Customization

### Customizing the Login Page

You can customize the login page using [Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_branding_index) (background picture, colors, logo).

### Integrating with a Web Service Based Identify Provider

You can build a custom directory that will wrap your webservice.

You can use the [Nuxeo Directory Connector](https://github.com/tiry/nuxeo-directory-connector) sample as a starting point.

**Related Documentation**

- [Authentication Chain Principles](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_authentication-chain-principles_index)
- [Form-Based Authentication](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_using-form-based-authentication_index)
- [Basic HTTP Authentication](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_using-basic-http-authentication_index)
- [Anonymous Authentication](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_using-anonymous-authentication_index)
- [LDAP and Active Directory](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_using-a-ldap-directory_index)

**Nuxeo Studio Community Cookbook**

- [Map SAML User Attributes to Nuxeo](https://github.com/nuxeo/nuxeo-studio-community-cookbook/blob/master/modules/nuxeo/saml-user-mapping)
