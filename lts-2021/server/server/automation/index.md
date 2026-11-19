---
"ft:title": "Automation"
"ft:originId": "nuxeo_nxdoc_2021_automation_index"
---
<!-- source: nxdoc\2021\automation\index.html -->

This page briefly presents what the Automation module is about. You can read the [full conceptual explanation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_content-automation-concepts_index) for a complete understanding.

!!! Tip
    **Hyland University:** Watch the related courses on Hyland University [Implement Business Logic](https://university.hyland.com/courses/e4055)

    <img src="../images/7c0aebe9-3299-4784-becf-72725a332e68.png" alt="implement-business-logic.png" width="450">


**Content Automation** is a Nuxeo service that exposes common actions you do on a Nuxeo application as atomic operations. You can then assemble them to create complex business rules and logic, without writing any Java code. In other words, Content Automation provides a high level API over Nuxeo services — an API made of operations that can be assembled in more complex automation chains. These operations and chains can be called [locally in Java](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_calling-automation-from-java_index), or remotely as being exposed via the [REST API](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_command-endpoint_index). Examples of business logic that you can implement with Automation are:

- My documents should have a topic field;
- Documents should be moved to another department when they are validated;
- Procedures should become obsolete after one year;
- Only the group “validators” can see it while the document is not published;
- ...

You can also [create new atomic operations](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_contributing-an-operation_index) (i.e. write a Java class that defines an operation) and contribute them, in addition to the set of built-in operations.

If you need to dynamically define the values of the operation parameters you can use scripting (e.g. EL syntax) to fetch the actual parameter values at execution time.

Studio can be used fordefining automation chains.

<!-- <img src="https://doc.nuxeo.com/assets/studio/2021/automation-chains/AutomationChainEdition.png" alt="image" width="600"> -->

!!! Tip
    The main goal of Content Automation is to enable users to rapidly build complex business logic without writing any Java code. First, they assemble the built-in set of atomic operations into complex chains. Then they can plug these chains inside the Nuxeo Platform as UI actions, event handlers, REST bindings and workflow logic.


**Nuxeo Studio Community Cookbook**

- [Automation Script Utilities](https://github.com/nuxeo/nuxeo-studio-community-cookbook/tree/master/modules/nuxeo/automation-script-utils)
