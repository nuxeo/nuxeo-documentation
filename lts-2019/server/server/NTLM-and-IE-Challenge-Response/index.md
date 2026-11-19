---
"ft:title": "NTLM and IE Challenge/Response"
"ft:originId": "nuxeo_nxdoc_1010_NTLM-and-IE-Challenge-Response_index"
---
<!-- source: nxdoc\1010\NTLM-and-IE-Challenge-Response\index.html -->

This plugin uses JCIFS to handle NTLM authentication. If you have troubles with latest version of IE on POST requests, please see [JCIFS instructions](https://jcifs.samba.org/src/docs/ntlmhttpauth.html#post).

To install this authentication plugin:

1. Download the [nuxeo-platform-login-ntlm plugin](https://maven.nuxeo.org/nexus/index.html#nexus-search;quick%7Enuxeo-platform-login-ntlm).
2. Put it in `$TOMCAT_HOME/nxserver/bundles` or `$JBOSS_HOME/server/default/deploy/nuxeo.ear/bundles` and restart the server.
3. Put the plugin into the authentication chain. [Contribute an XML extension](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-contribute-to-an-extension_index) from the following content. Adapt the `authenticationChain` element content with the list of plugins you want to use.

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

    Use `NTLM_AUTH`.

4. Create an [XML extension](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-contribute-to-an-extension_index) called `ntlm-auth-config.xml` with the following content:

        <component name="org.nuxeo.ecm.platform.authenticator.ntlm.config">

          <require>org.nuxeo.ecm.platform.ui.web.auth.WebEngineConfig</require>
          <require>org.nuxeo.ecm.platform.login.NTLM</require>

          <extension target="org.nuxeo.ecm.platform.ui.web.auth.service.PluggableAuthenticationService" point="authenticators">
            <authenticationPlugin name="NTLM_AUTH">
              <loginModulePlugin>Trusting_LM</loginModulePlugin>
              <parameters>
                <\!-\- Add here parameters for you domain, please ee [http://jcifs.samba.org/src/docs/ntlmhttpauth.html&nbsp];
                <parameter name="jcifs.http.domainController">MyControler</parameter>
                \-->
              </parameters>
            </authenticationPlugin>
          </extension>
        </component>

5. Adapt the content of the `loginModulePlugin` section.
6. Save.

**Related Documentation**

- [Authentication and User Management](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_authentication-and-user-management_index)
- [Configuration in nuxeo.conf file](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_configuration-parameters-index-nuxeoconf_index)
