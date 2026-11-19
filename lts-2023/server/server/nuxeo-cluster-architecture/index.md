---
"ft:title": "Nuxeo Cluster Architecture"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-cluster-architecture_index"
---
<!-- source: nxdoc\2023\nuxeo-cluster-architecture\index.html -->

The goal of this section is to explain the principles and components that can be included in a production-ready Nuxeo cluster architecture. It also gives insights on how to scale a Nuxeo cluster depending on your needs and set up a high availability architecture.

!!! Tip
    **Hyland University:** [Nuxeo Architecture Principals](https://university.hyland.com/courses/e4038) & [Nuxeo Reference Architecture](https://university.hyland.com/courses/e4137)<br>

    <img src="../images/2a075e0b-c150-4eeb-b248-b92650771b5a.png" alt="university_reference_architecture.png" width="450">


## Cluster Basics

Running Nuxeo in cluster mode addresses two important cases:

- **Scalability**: Adapt to varying load by adding or removing nodes
- **High Availability**: Supporting node failure without impacting activity

In order to scale out and provide high availability (HA), Nuxeo provides a simple clustering solution. When cluster mode is enabled, you can have several Nuxeo server nodes connected to the same services.

## Going Further

The Nuxeo cluster documentation pages are structured in the following order:

1. Understand the [main concepts](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-architecture-introduction_index) of a Nuxeo cluster architecture.
2. Explore each [components](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-architecture-components_index) of them, with a clear explanation of the component role, the related Nuxeo recommendations and required configuration.
3. Discover the different [reference architectures](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-reference-architectures_index).
4. Get a view on how to [scale out](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_nuxeo-scalability-options_index) a particular Nuxeo architecture component.
