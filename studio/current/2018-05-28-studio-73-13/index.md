---
"ft:title": "May 28, 2018"
"ft:originId": "nuxeo_studio_2018-05-28-studio-73-13_index"
---
<!-- source: studio\2018-05-28-studio-73-13\index.html -->

Selecting dependencies makes their content automatically available for use in Studio. There are several other usability improvements in Studio Designer that make life easier.

## Highlights

### Automatic Dependencies Registries Loading

When selecting a dependency in the application definition screen, Studio automatically loads the package's configuration. For example, when selecting the Nuxeo Drive package:

<img src="../images/17eefcba-e802-419e-8c0d-cd8502e50ef7.png" alt="Application Definition drive" width="580">

Schemas, document types, operations (pictured below) and more configuration items brought by Nuxeo Drive can be leveraged for you to reuse in your application. No need to declare and maintain them manually in your Studio registries anymore.

<img src="../images/2f4c91d4-5c4e-4032-8d0d-ab60af5b8ea1.png" alt="Application Definition Drive operations" width="450">

## Usability Improvements

### Simplified Operations Configuration

Configuring an operation in Studio Designer is now easier than ever thanks to several changes:

- Default options are compatible with the default automation chain created in Studio Modeler.
- Icons are suggested in the icon field

    <img src="../images/5a8c9c1f-49e4-4249-acda-289d0a3bc42a.png" alt="Operations Icon Suggestion" width="350">

- The input parameter field (used to send the initial input for the automation chain or script) is checked on Save to ensure the value entered matches the action slot you chose. If you use an invalid value, an error will be shown to guide you with the appropriate options:

    <img src="../images/0169fb8d-0074-4c40-80b2-3e90cd4ef4c3.png" alt="Operations slot input check" width="650">

    Work is in progress to provide autocomplete while typing in the field.


### Automated Document Type Label Translation Fallback

When configuring a document type, a label is required. If you do not create a translation file, Studio uses this label as a fallback option to show your users something clearer.

If you have already configured translations for your document type labels by uploading the corresponding files in Designer's **Resources** tab, they are kept, and override the configuration made in the **label** field.

### Simplified Theme configuration

The theme editor in Studio Designer supports left menu logo configuration. Just upload it and you are done!

Uploading a background image is also available from theme configuration, however, it requires CSS configuration. Upload the image you want. It is automatically renamed `background.png` following Web UI conventions. Then, add your configuration:

`--nuxeo-page-background: url(themes/myThemeName/background.png)`

...and you are done! Other CSS options like repeat and background color can be used as well.

<img src="../images/3612aaf7-1ab1-4b92-9d4c-48e60dd57f4b.png" alt="Theme Logo Background" width="650">

### Save Your Studio Designer Code Changes Using Ctrl+S

The `Ctrl+S` shortcut saves your changes in the "Switch to Code" option in Studio Designer.

## Noteworthy Improvements and Bugfixes

- When configuring a complex field in Studio Modeler, the generated label for these properties is easier to read. ([NXS-4606](https://jira.nuxeo.com/browse/NXS-4606)).
- If a `nuxeo-input` element bound to a float property is missing the step attribute, Studio Designer displays a warning. ([NXS-4625](https://jira.nuxeo.com/browse/NXS-4625)).
- Using an aggregate on a multi-valued complex property generates valid configuration. ([NXS-4462](https://jira.nuxeo.com/browse/NXS-4462)).
- When authentication is lost due to a timeout, Studio warns you, no matter where you are in the application. ([NXS-4634](https://jira.nuxeo.com/browse/NXS-4634)).
- Generic widgets for JSF UI can be configured. ([NXS-4731](https://jira.nuxeo.com/browse/NXS-4731)).
- Editing a UI item in Designer cannot result a duplicate entry. ([NXS-4419](https://jira.nuxeo.com/browse/NXS-4419), [NXS-4661](https://jira.nuxeo.com/browse/NXS-4661)).

[More information about bugs fixed in this version](https://jira.nuxeo.com/issues/?jql=project %3D NXS AND fixVersion IN %28'73.12','73.13'%29) is available in our bugtracking tool.
