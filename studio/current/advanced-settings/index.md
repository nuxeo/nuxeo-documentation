---
"ft:title": "Advanced Settings"
"ft:originId": "nuxeo_studio_advanced-settings_index"
---
<!-- source: studio\advanced-settings\index.html -->

Advanced settings enable you to configure Deployment Extensions, Web Services Filtering and XML Extensions in your Studio project.

!!! Tip
    **disabling a feature:** To disable a feature, click on the toggle button at the top-right of your screen.

    <img src="../images/toggle-branding.png" alt="image" width="150">


## Deployment Extensions

To configure the deployment of projects, users can define deployment extensions.

```
<extension target="pages#PAGES">
<page view-id="/nxstartup.xhtml"
action="#{startupHelper.initDomainAndFindStartupPage('Default domain','user_dashboard')}" />
</extension>
<extension target="web#SERVLET">
...
</extension>
```

For more information, see [Deployment Fragment Preprocessor](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_understanding-bundles-deployment_index).

!!! Note
    `extension` tags must be written directly at the root, not enclosed by any other tag.


## Web Services Filtering

This menu enables you to filter automation chains exposed to remote clients through REST API. Choose which operations must be protected when accessing them through REST and which must be disabled. Operations that are not listed here are by default accessible by everyone remotely through the REST API.

!!! Note
    Only non-UI operations can be exposed through REST. Bindings that have no constraints are ignored.


## XML Extensions

To configure Nuxeo Server, users can define any Nuxeo XML extension not covered by Studio editors. Using extension points, it is possible to go beyond what Studio enables and leverage Nuxeo products configurability even more.

For more information about contributing to extensions, see [Contributing using Nuxeo Studio](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-contribute-to-an-extension_index).
