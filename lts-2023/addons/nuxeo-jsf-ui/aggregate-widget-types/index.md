---
"ft:title": "Aggregate Widget Types"
"ft:originId": "nuxeo_nxdoc_2023_aggregate-widget-types_index"
---
<!-- source: nxdoc\2023\aggregate-widget-types\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


This page presents widget types to be used to display aggregate buckets.

As described in [Page Provider Aggregates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_page-provider-aggregates_index), you can define aggregates on content views based on Elasticsearch. In order to display and select the buckets returned by an aggregate, new widget types have been added to the platform.

The following picture shows the [default search](https://github.com/nuxeo/nuxeo-features/blob/6.0/nuxeo-search-ui/src/main/resources/OSGI-INF/search-contentviews-contrib.xml#L7) of Nuxeo Platform where you can see a couple of aggregate widget type in action on the left-hand side panel.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/page-provider-aggregates/aggregates.png" alt="image" width="600"> -->

Here is a table sumarizing the different type of widget to display aggregate buckets.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Widget</th>
<th>Name</th>
<th>Since</th>
<th>Specificity</th>
<th>Example (when available)</th>
<th>Compatible Aggregate Type</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong><a href="http://showcase.nuxeo.com/nuxeo/layoutDemo/selectManyCheckboxAggregateWidget">Checkbox</a></strong></td>
<td><code>selectManyCheckboxAggregate</code></td>
<td>6.0</td>
<td></td>
<td></td>
<td rowspan="8"><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_page-provider-aggregates_index">Term Aggregate</a> <a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_page-provider-aggregates_index">Significant Term Aggregate</a></td>
</tr>
<tr>
<td><strong><a href="http://showcase.nuxeo.com/nuxeo/layoutDemo/selectManyListboxAggregateWidget">Select</a></strong></td>
<td><code>selectManyListboxAggregate</code></td>
<td>6.0</td>
<td></td>
<td></td>
</tr>
<tr>
<td><strong><a href="http://showcase.nuxeo.com/nuxeo/layoutDemo/selectManyCheckboxDirectoryAggregateWidget">Directory Checkbox</a></strong></td>
<td><code>selectManyCheckboxDirectoryAggregate</code></td>
<td>6.0</td>
<td>See section Directory Terms Aggregate Widget Types</td>
<td><a href="https://github.com/nuxeo/nuxeo-features/blob/release-6.0/nuxeo-search-ui/src/main/resources/OSGI-INF/search-contentviews-contrib.xml#L622">dc_coverage_agg</a></td>
</tr>
<tr>
<td><strong><a href="http://showcase.nuxeo.com/nuxeo/layoutDemo/selectManyListboxDirectoryAggregateWidget">Directory Select</a></strong></td>
<td><code>selectManyListboxDirectoryAggregate</code></td>
<td>6.0</td>
<td></td>
<td></td>
</tr>
<tr>
<td><strong>Document Checkbox</strong></td>
<td><code>selectManyCheckboxDocumentAggregate</code></td>
<td>6.0</td>
<td>See section Document Terms Aggregate Widget Types</td>
<td></td>
</tr>
<tr>
<td><strong>Document Select</strong></td>
<td><code>selectManyListboxDocumentAggregate</code></td>
<td>6.0</td>
<td></td>
<td></td>
</tr>
<tr>
<td><strong>User Checkbox</strong></td>
<td><code>selectManyCheckboxUserAggregate</code></td>
<td>6.0</td>
<td>See section User Terms Aggregate Widget Types</td>
<td></td>
</tr>
<tr>
<td><strong>User Select</strong></td>
<td><code>selectManyListboxUserAggregate</code></td>
<td>6.0</td>
<td></td>
<td><a href="https://github.com/nuxeo/nuxeo-features/blob/release-6.0/nuxeo-search-ui/src/main/resources/OSGI-INF/search-contentviews-contrib.xml#L459">dc_creator_agg</a></td>
</tr>
<tr>
<td><strong>Histogram Checkbox</strong></td>
<td><code>selectManyCheckboxHistogramAggregate</code></td>
<td>6.0</td>
<td></td>
<td></td>
<td rowspan="2"><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_page-provider-aggregates_index">Histogram Aggregate</a></td>
</tr>
<tr>
<td><strong>Histogram Select</strong></td>
<td><code>selectManyListboxHistogramAggregate</code></td>
<td>6.0</td>
<td></td>
<td></td>
</tr>
<tr>
<td><strong>Date Histogram Checkbox</strong></td>
<td><code>selectManyCheckboxDateHistogramAggregate</code></td>
<td>6.0</td>
<td></td>
<td><a href="https://github.com/nuxeo/nuxeo-features/blob/release-6.0/nuxeo-search-ui/src/main/resources/OSGI-INF/search-contentviews-contrib.xml#L362">dc_created_agg</a></td>
<td rowspan="2"><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_page-provider-aggregates_index">Date Histogram Aggregate</a></td>
</tr>
<tr>
<td><strong>Date Histogram Select</strong></td>
<td><code>selectManyListboxDateHistogramAggregate</code></td>
<td>6.0</td>
<td></td>
<td></td>
</tr>
<tr>
<td><strong>Range Checkbox</strong></td>
<td><code>selectManyCheckboxRangeAggregate</code></td>
<td>6.0</td>
<td>See section Range Aggregate Widget Types</td>
<td><a href="https://github.com/nuxeo/nuxeo-features/blob/release-6.0/nuxeo-search-ui/src/main/resources/OSGI-INF/search-contentviews-contrib.xml#L657">common_size_agg</a></td>
<td rowspan="2"><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_page-provider-aggregates_index">Range Aggregate</a></td>
</tr>
<tr>
<td><strong>Range Select</strong></td>
<td><code>selectManyListboxRangeAggregate</code></td>
<td>6.0</td>
<td></td>
<td></td>
</tr>
<tr>
<td><strong>Date Range Checkbox</strong></td>
<td><code>selectManyCheckboxDateRangeAggregate</code></td>
<td>6.0</td>
<td></td>
<td><a href="https://github.com/nuxeo/nuxeo-features/blob/release-6.0/nuxeo-search-ui/src/main/resources/OSGI-INF/search-contentviews-contrib.xml#L404">dc_modified_agg</a></td>
<td rowspan="2"><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_page-provider-aggregates_index">Date Range Aggregate</a></td>
</tr>
<tr>
<td><strong>Date Range Select</strong></td>
<td><code>selectManyListboxDateRangeAggregate</code></td>
<td>6.0</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

All these widget types have an important property in common, `selectOptions`, which needs to be set with the list of bucket returned by the associated aggregate. This will always be:

```
<property name="selectOptions">#{contentView.pageProvider.aggregates['xxx'].extendedBuckets}</property>
```

where `xxx` is the id of aggregate (see [the page Page Provider Aggregates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_page-provider-aggregates_index)).

As you can see, each widget type is actually available with checkbox or select2.

All select2-based widgets have the following properties:

- `placeholder`: The placeholder of the select2 widget. Default is **Select a value**.
- `width`: The width of the select2 widget default is 100%.

All checkbox-based widget have the following properties:

- `moreLessLimit`: By default, only six buckets (i.e. checkboxes) are displayed. If there are more buckets, a 'More'/'Less' link will make show/hide the other buckets. Use this property to change this setting.
- `emptyChoiceMessage`: The message to be displayed when there are no returned buckets. Default is **No available result**.

## User Terms Aggregate Widget Types

Using one of these widget types will force to resolve the bucket key (i.e. the value stored in the document property) as a user id and will display its "Firstname Lastname" if any.

## Directory Terms Aggregate Widget Types

Using one of these widget types will force to resolve the bucket key (i.e. the value stored in the document property) as a directory entry and will display its localized label.

These widget types have the specific widget properties:

- `directoryName` : The name of the directory from which the entry must be resolved (**required**)
- `localize` : Whether the entry should be localized
- `dbl10n` : false (default) means the entry is to be localized from messages_xx.properties file. true means the directory directly support localization in dedicated columns.

## Document Terms Aggregate Widget Types

Using one of these widget types will force to resolve the bucket key (i.e. the value stored in the document property) as a document uuid and will display its title.

## Range Aggregate Widget Types

Range aggregates define a set of ranges for which we can define the label to be displayed. This is possible with the use of `selectOptions` on the widget definition. Here is an example with the range aggregate on [`common:size`](http://commonsize) :

```
<widget name="common_size_agg" type="selectManyCheckboxRangeAggregate">
  <fields>
    <field>defaults:common_size_agg</field>
  </fields>
  <widgetModes>
    <mode value="edit">#{contentView.pageProvider.hasAggregateSupport() ?
      'edit' : 'hidden'}</mode>
  </widgetModes>
  <properties widgetMode="any">
    <property name="selectOptions">#{contentView.pageProvider.aggregates['common_size_agg'].extendedBuckets}</property>
    <property name="localize">true</property>
  </properties>
  <selectOptions>
    <option itemLabel="label.aggregate.size.tiny" itemValue="tiny" />
    <option itemLabel="label.aggregate.size.small" itemValue="small" />
    <option itemLabel="label.aggregate.size.medium" itemValue="medium" />
    <option itemLabel="label.aggregate.size.big" itemValue="big" />
    <option itemLabel="label.aggregate.size.huge" itemValue="huge" />
  </selectOptions>
  <controls mode="any">
    <control name="supportInsideInputWidgetEffects">true</control>
  </controls>
</widget>
```

**Related Documentation**

- [How to Configure a Search Filter With Facets and Other Aggregates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-configure-a-search-filter-with-facets-and-other-aggregates_index)
- [Page Provider Aggregates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_page-provider-aggregates_index)
