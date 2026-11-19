---
"ft:title": "JSON Marshalling"
"ft:originId": "nuxeo_nxdoc_2023_json-marshalling_index"
---
<!-- source: nxdoc\2023\json-marshalling\index.html -->

The Nuxeo Platform provides an extensible and customizable marshalling service: [MarshallerRegistry](http://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewService/org.nuxeo.ecm.core.io.registry.MarshallerRegistry). This service allows you to use built-in marshallers but also to register your own

MarshallerRegistry allows you to:

- extend or override existing marshallers
- aggregate a marshaller from another
- configure the rendered JSON

The marshalling service is set up for the REST API v1 and the Automation server. Therefore, it is possible to operate all rendering parameters for the corresponding provided services.

The JSON generation and parsing is based on [Jackson](https://github.com/FasterXML/jackson).

**Check out our detailed documentation on JSON Marshalling:**

- [JSON Marshallers Provided by the Nuxeo Platform](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_default-json-marshallers_index)
- [Enriching, Extending and Overriding Existing Marshallers](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_enriching-extending-overriding-marshallers_index)
- [Creating Your Own Marshaller](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_creating-your-own-marshaller_index)
- [Parameterizing and Reusing Marshallers](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_parameterizing-reusing-marshallers_index)
- [Document JSON and Extended Fields](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_document-json-extended-fields_index)
- [Testing JSON Data](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_testing-json-data_index)
