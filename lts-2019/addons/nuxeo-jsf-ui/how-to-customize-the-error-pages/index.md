---
"ft:title": "HOWTO: Customize the Error Pages"
"ft:originId": "nuxeo_nxdoc_1010_how-to-customize-the-error-pages_index"
---
<!-- source: nxdoc\1010\how-to-customize-the-error-pages\index.html -->

There are three error pages in the Nuxeo Platform, each of them can be customized:

- `nuxeo_error.jsp`: This is the default error page
- `nuxeo_error_security.jsp`: It is displayed when a SecurityException is thrown
- `page_not_found.jsp`: It is displayed for an error 404

When the server is deployed, all theses pages are located at `server/default/deploy/nuxeo.ear/nuxeo.war/`. In the source code, these pages are located at `nuxeo-platform-webapp/src/main/resources/nuxeo.war/`.

You have to override this `nuxeo_error.jsp` page in a custom project.

1. Copy this page inside your custom project in the same relative location as it is in the original Nuxeo sources, that is in a comparable `nuxeo.war` directory.
2. Update the parts of the pages you want to customize.
3. The `deployment-fragment.xml` of your custom project should contain the following requirement to nicely deploy your customized version of the error pages.

        <require>org.nuxeo.ecm.webapp.ui</require>


**Related How-Tos**

- [HOWTO: Override a Template](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-override-a-template_index)
- [HOWTO: Declare the CSS and JavaScript Resources Used in Your Templates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-declare-the-css-and-javascript-resources-used-in-your-templates_index)
- [HOWTO: Customize the Login Page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-customize-the-login-page_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-index_index)

**Related Documentation**

- [Theme in Developer Documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_theme_index)
- [Branding in Studio Documentation](https://docs.hyland.com/access?ft:originId=nuxeo_studio_branding_index)
- [Runtime and Component Model](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_runtime-and-component-model_index)
- [JSF UI Framework](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_jsf-ui-framework_index)
- [Online UI Style Guide](http://showcase.nuxeo.com/nuxeo/styleGuide/)
