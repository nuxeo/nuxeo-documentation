---
"ft:title": "Content View - Enablement"
"ft:originId": "nuxeo_studio_content-view-enablement_index"
---
<!-- source: studio\content-view-enablement\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


If you selected the Search content view flag on the [Query & form tab of the content view](https://docs.hyland.com/access?ft:originId=nuxeo_studio_content-view-query-and-form-tab_index), you get an additional Enablement tab. This tab allows you to define under which circumstances the content view should be displayed in the Search tab drop down list. It shows the options below:

- **Action order**: Select the place of your content view in the Search drop down list. 0 makes the content view the default one.
- **Current user is a member of**: Indicate if the user needs to be member of a specific group to be displayed the search form.
- **Current user is administrator**: Indicate if the search should be restricted to administrators.
- **Custom EL expression**: See the page [Understand Expression and Scripting Languages Used in Nuxeo](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_understand-expression-and-scripting-languages-used-in-nuxeo_index).

<img src="../images/c8086bf2-b6f9-4181-a241-364918188226.png" alt="Content View Enablement tab" width="600">

You can report to the page [Filtering Options Reference Page](https://docs.hyland.com/access?ft:originId=nuxeo_studio_filtering-options-reference-page_index) for more information about each of these options.
