---
"ft:title": "HOWTO: Configure a Search Filter With Facets and Other Aggregates"
"ft:originId": "nuxeo_nxdoc_2023_how-to-configure-a-search-filter-with-facets-and-other-aggregates_index"
---
<!-- source: nxdoc\2023\how-to-configure-a-search-filter-with-facets-and-other-aggregates\index.html -->

!!! Tip
    This tutorial requires to have the JSF UI addon installed on your server. If you prefer to work with Web UI follow [this tutorial](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui-search_index).


Aggregation is a function where the data are grouped together according to certain criteria to form a single value of more significant meaning or measurement. Aggregates work as a data analytics tools by building analytic information over a set of documents. One of the most known aggregate is the Term Aggregate as known as facet.

Before you start using aggregates you may want to take a look to the document about the [different type of aggregates supported](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_aggregate-widget-types_index) and the [Page Provider](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_page-provider-aggregates_index).

!!! Tip
    **Hyland University:**

    Watch the related courses on Hyland University

    - [Configuring Searches in Nuxeo Studio Modeler & Designer](https://university.hyland.com/courses/e4141).

        <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/university/university-search.png" alt="image" width="450"> -->



Nuxeo Platform supports six different types of aggregates: Terms, Significant Terms, Range, Date Range, Histogram and Date Histogram. This how-to will help you to understand how to use them.

!!! Tip
    For more information about aggregates, see the [Elasticsearch Documentation about Aggregation](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/search-aggregations.html)


This how-to aims at showing you how to use the different types of aggregates available in Nuxeo Platform with a Contract document type. This how-to will guide you through the different steps of this process:

- Create a contract document type
- Create a new search content view

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-configure-a-search-filter-with-facets-and-other-aggregates/search_content_view.png" alt="image" width="600"> -->

## Prerequisites

**Studio Project Dependencies**<br>

Make sure that the Nuxeo JSF UI target package is checked in your project's Application Definition to get all the needed features in Nuxeo Studio.

**Required Studio Elements**

Before starting this how-to you will need to create the following elements in Studio:

- A Contract document type with 4 metadata: ContractNumber, OperationalHealthRating, RPMNumbers and SCDRelationshipHealthRating.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-configure-a-search-filter-with-facets-and-other-aggregates/schema_contract.png" alt="image" width="600"> -->

    !!! Tip
        See the how-to [How to Define a Document Type](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-define-a-document-type_index) for more detailed steps.


- A simple vocabulary **Rating** assigned to the OperationalHealthRating and SCDRelationshipHealthRating elements**:**

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-configure-a-search-filter-with-facets-and-other-aggregates/vocabulary_rating.png" alt="image" width="450"> -->

    !!! Tip
        For more details on vocabularies, see the [Data Lists and Directories section](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_data-lists-and-directories_index).



You should end up with something like this:

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-configure-a-search-filter-with-facets-and-other-aggregates/query_form.png" alt="image" width="600"> -->

## Creating a New Search Content View with Aggregates

1. Go to **Listing and Views** > **Content Views**.
2. Create a new content view called **Contracts**.
3. Fill in the Query & form page like this:

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-configure-a-search-filter-with-facets-and-other-aggregates/content_view.png" alt="image" width="600"> -->


Now that you have created your content view, you can customize it by adding different types of widgets and aggregates depending on your needs in the Search Layout part of the page.

### Full Text Widget

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-configure-a-search-filter-with-facets-and-other-aggregates/full_text_widget.png" alt="image" width="258"> -->

This widget allows you to do a full-text search on a particular field of a document.

1. Drag and drop a Container widget from the right to the grid.
2. Edit the container:

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>Studio Label</th>
    <th>Container Contract Number</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td><strong>Label</strong></td>
    <td>Contract Number</td>
    </tr>
    <tr>
    <td><strong>Handle Label</strong></td>
    <td>Yes</td>
    </tr>
    <tr>
    <td><strong>Display</strong></td>
    <td>Block (Label on top)</td>
    </tr>
    </tbody>
    </table>

3. Click on <!-- ![image](https://doc.nuxeo.com/assets/studio/2023/studio-icons-index/edit_subwidgets.png) -->, drag and drop the Contract Number widget from the right to the grid and edit it:

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>Studio Label</th>
    <th>Contract Number</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td><strong>Label</strong></td>
    <td>Contract Number</td>
    </tr>
    <tr>
    <td><strong>Hide Label</strong></td>
    <td>Yes</td>
    </tr>
    </tbody>
    </table>

4. Click on **Save**.
5. Click on **Go back to previous page**.

### Terms Aggregate

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-configure-a-search-filter-with-facets-and-other-aggregates/terms_aggregate.png" alt="image" width="255"> -->

The Terms aggregate works with text properties like vocabularies, here we work with the vocabulary Rating created at the beginning.

1. Drag and drop a Container widget from the right to the grid.

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>Studio Label</th>
    <th>Container Operational Health Rating</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td><strong>Label</strong></td>
    <td>Operational Health Rating</td>
    </tr>
    <tr>
    <td><strong>Handle Label</strong></td>
    <td>Yes</td>
    </tr>
    <tr>
    <td><strong>Display</strong></td>
    <td>Block (Label on top)</td>
    </tr>
    </tbody>
    </table>

2. Click on <!-- ![image](https://doc.nuxeo.com/assets/studio/2023/studio-icons-index/edit_subwidgets.png) -->, drag and drop the Terms aggregate from the right to the grid.
3. Select **Contract** > **OperationalHealthRating** > **Ok**.
4. Fill the Layout widget Editor:

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>Studio Label</th>
    <th>Terms</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td><strong>Label</strong></td>
    <td>Operational Health Rating</td>
    </tr>
    <tr>
    <td><strong>Hide Label</strong></td>
    <td>Yes</td>
    </tr>
    <tr>
    <td><strong>Widget Type</strong></td>
    <td>Directory Checkbox</td>
    </tr>
    <tr>
    <td><strong>Vocabulary</strong></td>
    <td>Rating</td>
    </tr>
    <tr>
    <td><strong>Layout</strong></td>
    <td>Page direction</td>
    </tr>
    </tbody>
    </table>

5. Click on **Save**.
6. Click on **Go back to previous page**.

### Significant Terms Aggregate

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-configure-a-search-filter-with-facets-and-other-aggregates/significant_terms_aggregate.png" alt="image" width="245"> -->

This aggregate returns significant occurrences of terms in a set, not just the most used ones. A term is judged "significant" if there is a noticeable difference in the frequency in which a term appears in the subset and in the background.

1. Drag and drop a Container widget from the right to the grid.
2. Edit the container:

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>Studio Label</th>
    <th>Container Significant Terms</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td><strong>Label</strong></td>
    <td>Significant Terms</td>
    </tr>
    <tr>
    <td><strong>Handle Label</strong></td>
    <td>Yes</td>
    </tr>
    <tr>
    <td><strong>Display</strong></td>
    <td>Block (Label on top)</td>
    </tr>
    </tbody>
    </table>

3. Click on <!-- ![image](https://doc.nuxeo.com/assets/studio/2023/studio-icons-index/edit_subwidgets.png) -->, drag and drop the Significant Terms aggregate from the right to the grid.
4. Select **dublincore** > **Source** and click on **OK**.
5. Fill the Layout widget Editor:

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>Studio Label</th>
    <th>Significant Terms</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td><strong>Label</strong></td>
    <td>Significant Terms</td>
    </tr>
    <tr>
    <td><strong>Hide Label</strong></td>
    <td>Yes</td>
    </tr>
    <tr>
    <td><strong>Widget Type</strong></td>
    <td>Checkbox</td>
    </tr>
    <tr>
    <td><strong>Layout</strong></td>
    <td>Page direction</td>
    </tr>
    </tbody>
    </table>

6. Click on **Save.**
7. Click on **Go back to previous page**.

### Date Range Aggregate

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-configure-a-search-filter-with-facets-and-other-aggregates/date_range_aggregate.png" alt="image" width="251"> -->

This aggregate is dedicated to date values. It allows you to see the documents created over a certain period of time. Note that the "From" values are included and the "To" values are excluded for each range defined.

1. Drag and drop a Container widget from the right to the grid.
2. Edit the container:

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>Studio Label</th>
    <th>Container Creation Date</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td><strong>Label</strong></td>
    <td>Creation Date</td>
    </tr>
    <tr>
    <td><strong>Handle Label</strong></td>
    <td>Yes</td>
    </tr>
    <tr>
    <td><strong>Display</strong></td>
    <td>Block (Label on top)</td>
    </tr>
    </tbody>
    </table>

3. Click on <!-- ![image](https://doc.nuxeo.com/assets/studio/2023/studio-icons-index/edit_subwidgets.png) -->, drag and drop the Date Range aggregate from the right to the grid.
4. Select **dublincore** > **Created** and click on **OK**.
5. Fill the Layout widget Editor:

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>Studio Label</th>
    <th>Creation Date</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td><strong>Label</strong></td>
    <td>Creation Date</td>
    </tr>
    <tr>
    <td><strong>Hide Label</strong></td>
    <td>Yes</td>
    </tr>
    <tr>
    <td><strong>Date Ranges</strong></td>
    <td><ul><li>Label: <code>Last year</code> From: <code>now-1y</code> To: <code>now-1M</code></li> <li>Label: <code>Last month</code> From: <code>now-1M</code> To: <code>now-7d</code></li> <li>Label: <code>Last week</code> From: <code>now-7d</code> To: <code>now-24H</code></li> <li>Label: <code>Last 24h</code> From: <code>now-24H</code> To: <code>now</code></li></ul></td>
    </tr>
    <tr>
    <td><strong>Widget Type</strong></td>
    <td>Date Range Checkbox</td>
    </tr>
    <tr>
    <td><strong>Layout</strong></td>
    <td>Page direction</td>
    </tr>
    </tbody>
    </table>

6. Click on **Save.**
7. Click on **Go back to previous page**.

### Range Aggregate

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/how-to-configure-a-search-filter-with-facets-and-other-aggregates/range_aggregate.png" alt="image" width="249"> -->

This aggregate allows you to define a set of ranges and works as the date range aggregate. You can, for example, create range with price, ages etc. Here we will range by RPM Numbers.

1. Drag and drop a Container widget from the right to the grid.
2. Edit the container:

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>Studio Label</th>
    <th>Container RPM Numbers</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td><strong>Label</strong></td>
    <td>RPM Numbers</td>
    </tr>
    <tr>
    <td><strong>Handle Label</strong></td>
    <td>Yes</td>
    </tr>
    <tr>
    <td><strong>Display</strong></td>
    <td>Block (Label on top)</td>
    </tr>
    </tbody>
    </table>

3. Click on <!-- ![image](https://doc.nuxeo.com/assets/studio/2023/studio-icons-index/edit_subwidgets.png) -->, drag and drop the Range aggregate from the right to the grid.
4. Select **Contract** > **RPMNumbers** and click on **OK**.
5. Fill the Layout widget Editor:

    <table width="75%" border="1" cellpadding="10" cellspacing="0">
    <thead>
    <tr>
    <th>Studio Label</th>
    <th>RPM Numbers</th>
    </tr>
    </thead>
    <tbody>
    <tr>
    <td><strong>Label</strong></td>
    <td>RPM Numbers</td>
    </tr>
    <tr>
    <td><strong>Hide Label</strong></td>
    <td>Yes</td>
    </tr>
    <tr>
    <td><strong>Ranges</strong></td>
    <td><ul><li>Label: <code>Less than 10</code> From: <code>0</code> To: <code>10</code></li> <li>Label: <code>Between 11 and 100</code> From: <code>11</code> To: <code>100</code></li> <li>Label: <code>More than 100</code> From: <code>101</code> To: <code>100,000</code></li></ul></td>
    </tr>
    <tr>
    <td><strong>Widget Type</strong></td>
    <td>Range Checkbox</td>
    </tr>
    <tr>
    <td><strong>Layout</strong></td>
    <td>Page direction</td>
    </tr>
    </tbody>
    </table>

6. Click on **Save**.
7. Click on **Go back to previous page**.

### Deploying Changes on Your Nuxeo Platform Instance

1. Go to your Nuxeo Platform instance,
2. Connect as Administrator with Administrator password,
3. Click on **Admin Center** > **Update Center** > **Nuxeo Studio,**
4. Click on the **Update** button,
5. Go in a workspace and create a new Contract.

**Related Documentation**

- [Search Setup](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_search-setup_index)
- [Configuring the Elasticsearch Mapping](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_configuring-the-elasticsearch-mapping_index)
- [Aggregate Widget Types](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_aggregate-widget-types_index)
- [How to Make a Page Provider or Content View Query Elasticsearch Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-make-a-page-provider-or-content-view-query-elasticsearch-index_index)
