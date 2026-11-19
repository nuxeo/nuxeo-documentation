---
"ft:title": "Schemas"
"ft:originId": "nuxeo_studio_schemas_index"
---
<!-- source: studio\schemas\index.html -->

!!! Tip
    **Hyland University:** Watch the related content in Hyland University:<br> [Course on Content Model Design in Nuxeo Studio](https://university.hyland.com/courses/e4024)<br> [Expert Session on Content Modeling Options](https://university.hyland.com/courses/e4025)

    <img src="../images/27d822b7-7815-48e0-95ad-0ff102a284d2.png" alt="doctypes_university.png" width="450">


## Concept

A schema in Nuxeo Studio is dedicated to define a list of metadata. If you are not comfortable with this typical ECM notion, please read more about documents, properties and schemas in the [Essential Nuxeo Platform Terminology](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_essential-nuxeo-platform-terminology_index).

Note that schemas can be defined directly from the **Documents** menu. One would configure a schema here when sharing of the definition among multiple document types is known from the beginning.

!!! Tip
    **disabling a feature:** To disable a feature, click on the toggle button at the top-right of your screen.

    <img src="../images/toggle-branding.png" alt="image" width="150">


## Creating a Schema

To create a schema, click on **New**.

<img src="../images/3224beb7-68b7-4428-8c1c-ae8abea90b04.png" alt="Create schema" width="350">

- **Feature ID**: The id of the schema. Will be used as the technical id of the schema. It should not contain spaces or special characters.
- **Schema Prefix**: Prefix of the schema. Prefix is used when referencing a document property (ex: `dc:title` for the Title property in the Dublin Core schema), for instance in an [NXQL](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_nxql_index) query.

!!! Note
    **Schema names and prefixes:** You should carefully choose your schema names and prefixes. There will be many references to them in your project (layouts, automation, NXQL queries). Nuxeo Studio doesn't yet handle completely schema refactoring. Furthermore, once you deployed, if you change a schema name or prefix, you will have to operate a data migration. We suggest you to use name like **my_schema_name** (lowercase, word separated by an underscore) for the feature id and something shorter for the prefix like **msn**. See the [Naming Conventions](https://docs.hyland.com/access?ft:originId=nuxeo_studio_naming-conventions_index) page for more tips on ids and names recommendation in Nuxeo Studio.


**Advanced configuration**

- **Mode:**

    - **Default**: The schema is editable in Nuxeo Studio from scratch, with Studio capabilities
    - **Initialize**: The schema is editable in Nuxeo Studio with Studio capabilities, and is pre-initialized from an external resource (see the [Resources](https://docs.hyland.com/access?ft:originId=nuxeo_studio_resources_index) section)
    - **Import**: The schema is not editable in Nuxeo Studio, it is initialized from an external resource (see the [Resources](https://docs.hyland.com/access?ft:originId=nuxeo_studio_resources_index) section) and is deployed with your Nuxeo plugin
    - **Reference**: The schema is not editable in Nuxeo Studio, it is initialized from an external resource (see the [Resources](https://docs.hyland.com/access?ft:originId=nuxeo_studio_resources_index) section) and is not deployed with Nuxeo plugin. This is useful if the schema is deployed from another Nuxeo plugin but you need to refer it in your project.

- **Allow nested complex types:** By default, you can only choose one level of Complex type. If you select this parameter you will have the possibility to have a Complex type at each level of your schema. Make sure that this is useful for your application before choosing it.

## Editing a Schema

### Nuxeo Platform LTS 2015 and Later

<img src="../images/5a6b549f-f0ce-40f5-8793-ee7337c0f38a.png" alt="Custom Doc Schema" width="650">

1. Click on the **Add field** button.
2. Fill in the field properties:

    - **Field Name**: The name of the field.

        !!! Note
            You should carefully choose the field/property names, as changing them after going live requires a data migration. Furthermore, Nuxeo Studio doesn't handle property refactoring completely yet.


    - **Type**: The type of the field. Possible types are:

        - **String**: A string of characters
        - **Boolean**: True or false field type
        - **Integer**: An integer number
        - **Floating point**: A fractional number
        - **Date**: A date and time value
        - **Blob**: The property will be a binary
        - **Complex**: A complex type will let you define a complex field like an address storing street, zip code, etc... for instance.
        - **Directory**: The values for this field will be taken from a directory.
        - **User/Group**: The field values will be users and / or groups.
        - **Document**: The field value will be the id of a document.

    - **Multi-valued**: Check this box if you want the property to be a list (a list of blobs, a list of booleans, a list of dates, ...).
    - **Default Value**: Sets a default value on the property at document creation time.

3. Click on the **Edit** button to configure validation rules directly from the schema. This prevents you from setting them up later from layout definition screens or automation chains for instance, possibly several times. Setting up validation rules on the schema assures you consistency.

    <img src="../images/custom_doc_schema_validation_rules.png" alt="image" width="500">

    Depending on the type of the field, you can have different constraints available.

    - **Mandatory**: This field will be be required to create or update the document.
    - **Text format** : Indicate if the value for this field should respect a pattern. You can select a predefined pattern in the drop down list (not empty, email address pattern, etc.).
    - **Text length**: Indicate the minimum and maximum numbers of characters the value must have for this field.
    - **Numeric range**: Indicate the minimum and maximum numeric value for this field.To know more about validation rules, take a look at the page [Field Constraints and Validation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_field-constraints-and-validation_index).

4. Click on **Schema** to go back to the schema definition.

    <img src="../images/back_to_schema.png" alt="image" width="450">

5. Add as many fields as needed.
6. Save.

### Nuxeo Platform 6.0 and Older

<img src="../images/f222e360-bb5b-4c36-9b40-8216857fa723.png" alt="Custom Doc Schema 6.0 " width="650">

1. Click on the **Add field** button.
2. Fill in the field properties:

    - **Field Name**: The name of the field.

        !!! Note
            You should carefully choose the field/property names, as changing them after going live requires a data migration. Furthermore, Nuxeo Studio doesn't handle property refactoring completely yet.


    - **Type**: The type of the field. Possible types are:

        - **String**: A string of characters
        - **Boolean**: True or false field type
        - **Integer**: An integer number
        - **Floating point**: A fractional number
        - **Date**: A date and time value
        - **Blob**: The property will be a binary
        - **Complex**: A complex type will let you define a complex field like an address storing street, zip code, etc... for instance.

    - **Multi-valued**: Check this box if you want the property to be a list (a list of blobs, a list of booleans, a list of dates, ...).
    - **Default Value**: Sets a default value on the property at document creation time.

3. Add as many fields as needed.
4. Save.

**Related Studio Documentation**

- [Documents](https://docs.hyland.com/access?ft:originId=nuxeo_studio_documents_index)
- [Resources](https://docs.hyland.com/access?ft:originId=nuxeo_studio_resources_index)

**Related How-Tos**

- [How to Add Complex Fields on Your Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-add-complex-fields-on-your-document-type_index)
- [How to Define a Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-define-a-document-type_index)
