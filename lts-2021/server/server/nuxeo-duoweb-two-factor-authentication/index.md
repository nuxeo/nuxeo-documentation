---
"ft:title": "Nuxeo DuoWeb Two-Factor Authentication"
"ft:originId": "nuxeo_nxdoc_2021_nuxeo-duoweb-two-factor-authentication_index"
---
<!-- source: nxdoc\2021\nuxeo-duoweb-two-factor-authentication\index.html -->

The [Nuxeo addon nuxeo-duoweb-authentication](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-duoweb-authentication) is an integration of [DuoWeb](http://www.duosecurity.com) access in Nuxeo login plugin and provides two-factor authentication through the Nuxeo login page.

This plugin is available for Nuxeo Platform 5.8 and above.

!!! Tip
    **Configuration:** Please refer to this [README](https://github.com/nuxeo/nuxeo/blob/master/addons/nuxeo-duoweb-authentication/README.md) to configure and activate the addon on your Nuxeo instance.


The two factors authentication is executing the following steps:

1. Login with your Nuxeo credentials.

    <img src="../images/img0.png" alt="image" width="500">

2. Bind/Use your Duo application to check identity through your mobile phone.

    <img src="../images/img.png" alt="image" width="500">

3. Confirm identity authorization with your mobile phone.

    <img src="../images/img2.png" alt="image" width="400">


## Login Plugin Configuration

You must [subscribe](https://signup.duosecurity.com/) to DuoWeb services and follow [DuoWeb documentation](https://www.duosecurity.com/docs/duoweb) to create all DuoWeb Keys.

After installing the plugin, make sure before starting to include your DuoWeb Keys (provided by DuoWeb) in the following configuration file `NUXEO_HOME/templates/duoweb-authentication/config/duo-authentication-config.xml`:

```
<component name="org.nuxeo.duo.factors.login.contrib">

<require>org.nuxeo.ecm.platform.ui.web.auth.WebEngineConfig</require>

<documentation>
  This authentication plugin processes DuoWeb Two Factors Authentication
</documentation>

<extension
        target="org.nuxeo.ecm.platform.ui.web.auth.service.PluggableAuthenticationService"
        point="authenticators">
  <authenticationPlugin name="DUO_TWO_FACTORS_AUTH"
                        enabled="true"
                        class="org.nuxeo.duoweb.factors.DuoFactorsAuthenticator">
    <loginModulePlugin>Trusting_LM</loginModulePlugin>
    <parameters>
      <parameter name="IKEY">YOUR_INTEGRATION_KEY</parameter>
      <parameter name="SKEY">YOUR_SECRET_KEY</parameter>
      <parameter name="AKEY">YOUR_APPLICATION_KEY</parameter>
      <parameter name="HOST">YOUR_API_HOSTNAME</parameter>
    </parameters>
  </authenticationPlugin>
</extension>

<extension
        target="org.nuxeo.ecm.platform.ui.web.auth.service.PluggableAuthenticationService"
        point="chain">
  <authenticationChain>
    <plugins>
      <plugin>DUO_TWO_FACTORS_AUTH</plugin>
    </plugins>
  </authenticationChain>
</extension>

<extension point="openUrl" target="org.nuxeo.ecm.platform.ui.web.auth.service.PluggableAuthenticationService">
  <openUrl name="duoFactorsPattern">
    <grantPattern>/nuxeo/duofactors.jsp</grantPattern>
  </openUrl>
</extension>

</component>
```

The `YOUR_APPLICATION_KEY` can be generated as followed in [DuoWeb documentation](https://www.duosecurity.com/docs/duoweb#1.-generate-an-akey)

**Related Documentation**

- [Authentication and User Management](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_authentication-and-user-management_index)
- [Authentication Chain Principles](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_authentication-chain-principles_index)

**Related How-tos**

- [How to Customize the Login Page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-customize-the-login-page_index)
- [How to Contribute to an Extension](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-contribute-to-an-extension_index)
