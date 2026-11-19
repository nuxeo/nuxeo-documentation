---
"ft:title": "Using Application Templates"
"ft:originId": "nuxeo_studio_using-application-templates_index"
---
<!-- source: studio\using-application-templates\index.html -->

!!! Tip
    **Hyland University:** Watch the related courses on Hyland University:<br> [Expert Session on External Templates](https://university.hyland.com/courses/e4159).

    <img src="../images/university-external-template.png" alt="image" width="450">


**To import an Application Template:**

1. Go to **Configuration** > **External Templates** All the available templates are displayed. If this icon <img src="../images/unabled_small.png" alt="image" width="16"> is displayed, the template is not compatible with your project target version.
2. Click on **Details** to check what the template that you're interested in includes. A pop-up displays the list of all elements the template includes: definition of new documents, automation chains, icons, images, widgets...

    <img src="../images/a9c5181c-0426-47be-924a-d60a21595afb.png" alt="Application Template details " width="350">

3. Click on **Import this package**.
4. On the confirmation window, click on **OK**.<br> A pop-up appears, indicating that the import was successful.

    <img src="../images/f6b1df76-9744-4bf7-b67c-14da77c957b7.png" alt="Application Template Imported" width="350">

5. Click on **OK**.<br> The icon <img src="../images/STUDIO_tick_icon.png" alt="image" width="18"> is displayed next to the imported template, indicating that this template has been imported. Your project is reloaded with all the template's features.You can now browse your project with the new imported features and edit them.<br> If you modify something, Studio will indicate you that you broke some other configuration by displaying the errors, and you'll be able to adapt every dependent item. Also you'll be able to rename the imported features if needed.

!!! Tip
    **Using several application templates:** Some templates declare the same object. For instance two templates can declare the "Folder" document type. In that case, Nuxeo Studio will refuse to import the second template until you rename the previous object, to avoid collision.

    <img src="../images/698b4766-899d-4876-a33c-e9a191bb297d.png" alt="Application Template Import Result" width="350">
