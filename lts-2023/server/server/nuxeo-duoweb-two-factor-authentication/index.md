---
"ft:title": "Nuxeo DuoWeb Two-Factor Authentication"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-duoweb-two-factor-authentication_index"
---
<!-- source: nxdoc\2023\nuxeo-duoweb-two-factor-authentication\index.html -->

The [Nuxeo addon nuxeo-duoweb-authentication](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-duoweb-authentication) is an integration of [DuoWeb](https://duo.com/docs/duoweb) access in Nuxeo login plugin and provides two-factor authentication through the Nuxeo login page.

This plugin is available for Nuxeo Platform 5.8 and above.

!!! Tip
    **Configuration:** Please refer to this [README](https://github.com/nuxeo/nuxeo/blob/master/packages/nuxeo-duoweb-authentication-package/README.md) to configure and activate the addon on your Nuxeo instance.


The two factors authentication is executing the following steps:

1. Login with your Nuxeo credentials.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-duoweb-two-factor-authentication/img0.png" alt="image" width="500"> -->

2. Bind/Use your Duo application to check identity through your mobile phone.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-duoweb-two-factor-authentication/img.png" alt="image" width="500"> -->

3. Confirm identity authorization with your mobile phone.

## Login Plugin Configuration

You must [subscribe](https://signup.duo.com/) to DuoWeb services and follow [DuoWeb documentation](https://duo.com/docs/duoweb) to create all DuoWeb Keys.

After installing the plugin, make sure to define the following Nuxeo configuration properties before you start:

```
nuxeo.duoweb.clientId=
nuxeo.duoweb.clientSecret=
nuxeo.duoweb.host=
```

Optional properties:

```
# A health check of the Duo service is done at server startup. If the Duo service is not reachable, the server won't start
nuxeo.duoweb.skipHealthCheck=true
```

**Related Documentation**

- [Authentication and User Management](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_authentication-and-user-management_index)
- [Authentication Chain Principles](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_authentication-chain-principles_index)

**Related How-tos**

- [How to Customize the Login Page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-customize-the-login-page_index)
- [How to Contribute to an Extension](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-contribute-to-an-extension_index)
