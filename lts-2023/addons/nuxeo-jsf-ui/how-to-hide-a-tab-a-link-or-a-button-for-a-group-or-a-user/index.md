---
"ft:title": "HOWTO: Hide a Tab, a Link or a Button for a Group or a User - JSF UI"
"ft:originId": "nuxeo_nxdoc_2023_how-to-hide-a-tab-a-link-or-a-button-for-a-group-or-a-user_index"
---
<!-- source: nxdoc\2023\how-to-hide-a-tab-a-link-or-a-button-for-a-group-or-a-user\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


## Hiding an Action

Goal: hide the "`New`" button to all member of a group named `Group1`.

If you are looking for another button or link, you can find all the contributions extending the service `org.nuxeo.ecm.platform.actions.ActionService` for the point `actions` in the [Explorer](http://explorer.nuxeo.org/nuxeo/site/distribution/latest/viewExtensionPoint/org.nuxeo.ecm.platform.actions.ActionService--actions).

In this example, you will define a filter for the action "`New`", which should be hidden for members of a group `Group1`. The id of this action is `newDocument`.

1. The first thing you must do is to get the id of the action you would like to hide.The easiest way to do this is to activate the development mode in the UI. To get the information of an element in the UI, keep the 'shift' key pressed and mouse over the element you are looking for. A panel will display the information at the bottom of the page. The process to activate this mode is described here: [How to Activate UI Development Mode](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-activate-ui-development-mode_index) Get the id of the action "New"

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-hide-a-tab-a-link-or-a-button-for-a-group-or-a-user/uidevmode.png" alt="image" width="600"> -->

2. Add a contribution in your Studio project to create a filter for the action we would like to hide. This contribution extends the service `org.nuxeo.ecm.platform.actions.ActionService` for the point `actions`. Create also the filter `denyForGroup1`: In the same contribution, you have to extend the service `org.nuxeo.ecm.platform.actions.ActionService` for the point `filters`. Please refer to the section about [Filters and Access Controls](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_filters-and-access-controls_index).

    If you are not familiar with the contribution of an extension in Studio, please read this documentation: [How to Contribute to an Extension](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-contribute-to-an-extension_index).

    src/main/resources/OSGI-INF/actions-contribution.xml

        <extension target="org.nuxeo.ecm.platform.actions.ActionService"
          point="actions">
          <action id="newDocument">
            <filter-id>denyForGroup1</filter-id>
          </action>
        </extension>

        <extension target="org.nuxeo.ecm.platform.actions.ActionService"
          point="filters">
          <filter id="denyForGroup1">
            <rule grant="false">
              <group>Group1</group>
            </rule>
          </filter>
        </extension>

3. If you want to completely remove the action, the contribution is slightly different. You must add the parameter `enabled="false"` when defining the action.

    src/main/resources/OSGI-INF/actions-contribution.xml

        <extension target="org.nuxeo.ecm.platform.actions.ActionService"
          point="actions">
          <action id="newDocument" enabled="false" />
        </extension>


In this example, the name of the group to be excluded was hardcoded. It is also possible to create a method which returns a list of group names to exclude.

Find more information related to Actions and filters in the [documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_actions-links-buttons-icons-tabs-and-more_index) and details for the extension point in the [Explorer](http://explorer.nuxeo.org/nuxeo/site/distribution/latest/viewExtensionPoint/org.nuxeo.ecm.platform.actions.ActionService--filters).

## Disabling Tabs on Your Document Type Using Nuxeo Studio

When you [define new document types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-define-a-document-type_index), you can customize the tabs that are presented. On documents like notes or files, you can disable the tabs inherited from the extended Nuxeo document type using Studio.

This can be done on any document type, folderish or not.

**To disable tabs on your document type, in Studio:**

1. On your document type definition, click on the **Tabs** tab.
2. Check the tabs that you don't want to be displayed for your document (ex: Comment, History, Preview,...).
3. Click on **Save** so your changes are kept.

**Related How-Tos**

*[How to Contribute to an Extension](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-contribute-to-an-extension_index)* [How to Add a Button in the JSF UI](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-add-a-button-in-the-jsf-ui_index) *[How to Make the New Button Appear on a Custom Folderish Document](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-make-the-new-button-appear-on-a-custom-folderish-document_index)* [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-index_index)

**Related Documentation**

*[Actions Overview](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_actions-overview_index)* [Filters and Access Controls](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_filters-and-access-controls_index) *[Standard Action Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_standard-action-types_index)* [User actions categories](https://docs.hyland.com/access?ft:originId=nuxeo_studio_user-actions-categories_index)
