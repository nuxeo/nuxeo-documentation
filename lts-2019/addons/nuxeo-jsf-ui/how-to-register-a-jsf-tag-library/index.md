---
"ft:title": "HOWTO: Register a JSF Tag Library"
"ft:originId": "nuxeo_nxdoc_1010_how-to-register-a-jsf-tag-library_index"
---
<!-- source: nxdoc\1010\how-to-register-a-jsf-tag-library\index.html -->

When registering a new tag library for your application, you would usually declare the facelets taglib file in the `web.xml` configuration file.

As this parameter can only be declared once, and is already declared in the nuxeo base ui module, you cannot declare it using the Nuxeo deployment feature.

So you should declare your custom taglib by placing a file `mylibary.taglib.xml` in the `META-INF` folder of your custom jar: it will be registered automatically.

As a reminder, the tag library documentation file, `mylibrary.tld`, is usually placed in the same folder than the taglib file, but it is only used for documentation: it plays no role in the tags registration in the application.

**Related How-Tos**

- [JSF and Javascript](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_jsf-and-javascript_index)
- [Ajax4jsf Best Practices](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_ajax4jsf-best-practices_index)
- [Ajax Forms and Actions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_ajax-forms-and-actions_index)
- [HOWTO: Add a JSF Form Validation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-add-a-jsf-form-validation_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-index_index)

**Related Documentation**

- [JavaScript Client](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_javascript-client_index)
- [JSF UI Framework](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_jsf-ui-framework_index)
- [Nuxeo JSF UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeo-jsf-ui_index)
