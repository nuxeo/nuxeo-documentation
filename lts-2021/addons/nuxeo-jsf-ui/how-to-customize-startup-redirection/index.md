---
"ft:title": "HOWTO: Customize Startup Redirection - JSF UI"
"ft:originId": "nuxeo_nxdoc_2021_how-to-customize-startup-redirection_index"
---
<!-- source: nxdoc\2021\how-to-customize-startup-redirection\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


After connection, the startup page is defined by the method `StartupHelper.initDomainAndFindStartupPage`. If you want to customize the startup redirection, you have to override the method `initDomainAndFindStartupPage` in a custom class.

The following example presents a customization redirecting every user to the dashboard except for the Administrators:

```
@Name("startupHelper")
@Scope(SESSION)
@Install(precedence=DEPLOYMENT)
public class CustomStartupHelper extends StartupHelper {

    private static final long serialVersionUID = 1L;

    @Override
    @Begin(id = "#{conversationIdGenerator.nextMainConversationId}", join = true)
    public String initDomainAndFindStartupPage(String domainTitle, String viewId) {
        String result = super.initDomainAndFindStartupPage(domainTitle, viewId);
        if (((NuxeoPrincipal) documentManager.getPrincipal()).isAdministrator()) {
            return result;
        } else {
            return dashboardNavigationHelper.navigateToDashboard();
        }
    }
}
```

The method `initDomainAndFindStartupPage` must return an existing view id. For example, the following view id can be used to customize the redirection:

- **view_servers** to access the list of available servers
- **view_home** to access the dashboard of the current user
- **view_domains** to access the list of domains
- **search** to access the search page
