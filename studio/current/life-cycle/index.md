---
"ft:title": "Life Cycle"
"ft:originId": "nuxeo_studio_life-cycle_index"
---
<!-- source: studio\life-cycle\index.html -->

!!! Tip
    **Hyland University:** Watch the related content in Hyland University:<br> [Course on Content Model Design in Nuxeo Studio](https://university.hyland.com/courses/e4024)<br> [Expert Session on Content Modeling Options](https://university.hyland.com/courses/e4025)

    <img src="../images/27d822b7-7815-48e0-95ad-0ff102a284d2.png" alt="doctypes_university.png" width="450">


## Concept

A lifecycle is a set of **states** and transitions that apply to a document. One of the states is marked as being the "initial state" and is the state of the document when it is created. States that the document can hold depend on the transitions that are set between the states. Default lifecycle in Nuxeo contains following states: project, approved, obsolete. One could see lifecycle just as yet another metadata with a controlled list of values, but actually the framework provides API around lifecycle management, such as ability to "reset" the lifecycle of a document, and ability to "[follow](http://explorer.nuxeo.org/nuxeo/site/distribution/latest/viewOperation/Document.SetLifeCycle)" a transition.

## Editing a Lifecycle

<img src="../images/006c0623-cfc0-4b2b-95b2-7d7f75343593.png" alt="Lifecycle" width="600">

- You need to drop one and only one **initial state.**
- You can drop as many states as you want.
- From one state you can pull an arrow to another state and give a name to the transition by clicking on the edit icon that appear if you let the mouse over.
- Filling transitions name is not mandatory, the system will automatically name them with the rule : "to_"+state name.
- It is possible to have several arrows with the same transition name.

!!! Tip
    **disabling a feature:** To disable a feature, click on the toggle button at the top-right of your screen.

    <img src="../images/toggle-branding.png" alt="image" width="150">


**Related page**

- [Trash Service](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_trash-service_index)
