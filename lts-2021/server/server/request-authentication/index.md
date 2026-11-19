---
"ft:title": "Request Authentication"
"ft:originId": "nuxeo_nxdoc_2021_request-authentication_index"
---
<!-- source: nxdoc\2021\request-authentication\index.html -->

Request authentication depends on the configured authentication chain. Default authentication mode for API calls is Basic Authentication.

See [Authentication and User Management](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_authentication-and-user-management_index) for a comprehensive view on authentication possibilities with Nuxeo Platform. You should note that by default, the authentication chain used for API calls is [contributed via a specific endpoint](http://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewExtensionPoint/org.nuxeo.ecm.platform.ui.web.auth.service.PluggableAuthenticationService--specificChains) (and [one for command calls specifically](http://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewContribution/org.nuxeo.ecm.automation.server.auth.config--specificChains)).
