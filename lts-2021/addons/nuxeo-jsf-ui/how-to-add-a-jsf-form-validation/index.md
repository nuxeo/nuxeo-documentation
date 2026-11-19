---
"ft:title": "HOWTO: Add a JSF Form Validation"
"ft:originId": "nuxeo_nxdoc_2021_how-to-add-a-jsf-form-validation_index"
---
<!-- source: nxdoc\2021\how-to-add-a-jsf-form-validation\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


Discover how to add a JSF form validation to a JSF component to validate a field.

The document is created and updated using the 'create' or 'update' view. You can check values on this document before it is saved in the repository.

To validate field, you add a JSF validator to the JSF component controlling the field.

If you're using layouts, you can add it as a property to the widget in edit mode.

Without layout:

```
<h:inputText type="text" id="userNo" value="#{NumberBean.guess}" validator="#{NumberBean.validate}"/>
```

Inside a layout:

```
<widget name="title" type="text">
  <translated>true</translated>
  <fields>
    <field>dc:title</field>
  </fields>
  <properties mode="edit">
    <property name="validator">#{myValidatorBean.validateTitle}</property>
  </properties>
</widget>
```

The method `#{NumberBean.validate}` method will be called during Process Validations phase to perform correctness checks on the values of this component. The expression must evaluate to a public method that takes FacesContext, UIComponent, and Object parameters, with a return type of void.

If you need to cross validate fields of a document (i.e.: makes sure `dc:title` and `dc:description` are different), refer to the the [Cross validation with JSF](http://blogs.nuxeo.com/development/2009/03/cross-validation-with-jsf/) blog entry.

**Related How-Tos**

- [JSF and Javascript](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_jsf-and-javascript_index)
- [Ajax4jsf Best Practices](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_ajax4jsf-best-practices_index)
- [Ajax Forms and Actions](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_ajax-forms-and-actions_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-index_index)

**Related Documentation**

- [JavaScript Client](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_javascript-client_index)
- [JSF UI Framework](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_jsf-ui-framework_index)
- [Nuxeo JSF UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_nuxeo-jsf-ui_index)
