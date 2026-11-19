---
"ft:title": "Upgrade from 5.8 to 6.0"
"ft:originId": "nuxeo_nxdoc_1010_upgrade-from-58-to-60_index"
---
<!-- source: nxdoc\1010\upgrade-from-58-to-60\index.html -->

For the general upgrade process, see the [How to Upgrade Nuxeo](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrading-the-nuxeo-platform_index) page.

You may also be interested in the [6.0 Release Notes](http://nuxeo.github.io/releasenotes/6.0/).

This chapter highlights some major information about upgrade from Nuxeo Platform 5.8 LTS to Nuxeo Platform 6.0 LTS. We strongly encourage you to also have a quick read of the detailed list of[upgrade notes for 6.0](https://jira.nuxeo.com/issues/?jql=project%20in%20%28NXP%2C%20NXCM%29%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20IN%20%28%225.9.1%22%2C%20%225.9.2%22%2C%20%225.9.3%22%2C%20%225.9.4%22%2C%20%225.9.5%22%2C%20%226.0%22%20%29%20AND%20%28%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY%29%20ORDER%20BY%20component%20DESC%2C%20key%20DESC).

## 1. Updating Your Target Platform in Studio to Nuxeo Platform 6.0

You can read [how to Update the Version of Your Target Platform in Studio](https://docs.hyland.com/access?ft:originId=nuxeo_studio_update-the-version-of-your-target-platform_index). Due to some feature moves, you should also report to the page [Specific Upgrade Instructions](https://docs.hyland.com/access?ft:originId=nuxeo_studio_specific-upgrade-instructions_index) to migrate your project.

## 2. Defining Your Base Application

Upgrade your Nuxeo Packages dependency list. Several feature moves have been done between 5.8 LTS and 6.0 LTS, with some features being moved in separate packages, some deprecated, some "migrated". You should read the page [packages changes and deprecation](https://docs.hyland.com/access?ft:originId=nuxeo_admindoc_60_packaging-changes-and-deprecations_index).

## 3. Deciding How You Would like to Use Elasticsearch

Nuxeo Platform 6.0 comes with Elasticsearch, which brings you more scalability and new features in terms of search experience ([more accurate full text search](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_60_configuring-the-elasticsearch-mapping_index) + [facets and aggregates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_60_page-provider-aggregates_index)).

### Page Providers and Content Views

It is easy to override existing queries of your application to [define the ones that should hit the Elasticsearch index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_60_how-to-make-a-page-provider-or-content-view-query-elasticsearch-index_index).

You can also read the page [How to Configure a Search Filter With Facets and Other Aggregates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_60_how-to-configure-a-search-filter-with-facets-and-other-aggregates_index) for configuring facets (aka aggregates) on a given content view.

### Migrating Negative Permissions

In Nuxeo Platform 6.0, negative permissions (i.e. Deny Read to John) are disabled by default.

Elasticsearch is not compliant with negative permissions. If some code or Nuxeo Studio configuration sets such negative permissions, you should remove those part of code/configuration. More generally, if you were using negative ACLs in your previous version of the Nuxeo Platform, you will need to reorganize your security policy.

If you don’t use Elasticsearch, you can re-enable negative ACL (deny permissions) in the UI by adding the following line to your [nuxeo.conf](https://docs.hyland.com/access?ft:originId=nuxeo_admindoc_60_configuration-parameters-index-nuxeoconf_index):

```
nuxeo.security.allowNegativeACL=true
```

### Upgrading Your Production Architecture

Elasticsearch is not mandatory: you can [keep on querying VCS (the database)](https://docs.hyland.com/access?ft:originId=nuxeo_admindoc_60_elasticsearch-setup_index) and use the database full-text index.

!!! Caution
    If you want to benefit from the Elasticsearch Indexing Service in production, which is enabled by default, you should setup[an Elasticsearch cluster](https://docs.hyland.com/access?ft:originId=nuxeo_admindoc_60_elasticsearch-setup_index) and you need to [index the existing content](https://docs.hyland.com/access?ft:originId=nuxeo_admindoc_60_elasticsearch-setup_index).


## 4. Migrating Your Custom Java Code

### Migrating to Maven 3

Nuxeo Platform now uses Maven 3 for building.

### Migrating Your Custom Code and Templates

Nuxeo Platform has been migrated to JSF2. If you have implemented some custom UI templates, you should migrate them to JSF2 too. [A tool is provided](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_60_upgrade-to-jsf2_index) to help you auditing what has been done.

More information on the page [Upgrade to JSF2](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_60_upgrade-to-jsf2_index).

#### Tooltip Library Change

Tooltip library has been changed from jQuery tooltip to tipsy, see [NXP-13842](https://jira.nuxeo.com/browse/NXP-13842).

If you were using this library, you should remove calls similar too:

```
<script>
  jQuery(document).ready(function() {
    jQuery(".widgetHelpLabel").tooltip({relative: true, position: 'bottom center'});
  });
</script>
```

To enable a tooltip on any HTML element, specify the tooltip content in the 'title' attribute and add 'tipsyShow' css style class, for example:

```
<h:outputText value="#{myLabel}"
  styleClass="tipsyShow tipsyGravityNW" />
```

### Migrating your Security Policy or Versioning Service

If you have Java code implementing a [SecurityPolicy](http://community.nuxeo.com/api/nuxeo/release-6.0/javadoc/org/nuxeo/ecm/core/security/SecurityPolicy.html) (defined using the [policies](http://explorer.nuxeo.com/nuxeo/site/distribution/Nuxeo%20Platform-6.0/viewExtensionPoint/org.nuxeo.ecm.core.security.SecurityService--policies) extension point), or a [VersioningService](http://community.nuxeo.com/api/nuxeo/release-6.0/javadoc/org/nuxeo/ecm/core/versioning/VersioningService.html) (defined using the [versioningService](http://explorer.nuxeo.com/nuxeo/site/distribution/Nuxeo%20Platform-6.0/viewExtensionPoint/org.nuxeo.ecm.core.versioning.VersioningService--versioningService) extension point), your code uses the low-level [Document](http://community.nuxeo.com/api/nuxeo/release-6.0/javadoc/org/nuxeo/ecm/core/model/Document.html) interface which changed a bit in Nuxeo Platform 6.0. In particular, to get a property's value you need to use the [getPropertyValue](http://community.nuxeo.com/api/nuxeo/release-6.0/javadoc/org/nuxeo/ecm/core/model/Document.html#getPropertyValue(java.lang.String)) method directly, as the getProperty method doesn't exist anymore. This does not impact functionality.

## 5. Setting up Caches for Directories

If your directories, wether for vocabularies, users or groups, were already using a cache, you must update them to use new caches.

1. [Define two new core caches](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_60_how-to-configure-a-new-directory-cache_index) (one for entry with references, another for entry without references) contributed to `org.nuxeo.ecm.core.cache.CacheServiceImpl`.
2. In these caches define your implementation `class`, `maxSize`, `ttl` and `concurrencyLevel`.
3. Remove the deprecated tags from the directory config file:

    - `cacheMaxSize`
    - `cacheTimeOut`

4. Add new tags with your cache name in the directory config file:

    - `cacheEntryName`
    - `cacheEntryWithoutReferencesName`


## 6. If You Were Using the REST API in 5.8

- "Rest Contributors" have been renamed "Content Enrichers”, and the extension points has been modified. See the [Content Enricher page](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_60_content-enricher_index).
- The Nuxeo Platform now returns all the properties by default on the Rest API. if you want to limit the schemas you want to get client side, you should specify them explicitly using the `X-NXDocumentProperties` header.
- URL of the binary that is given in the “data” property of the JSON object has changed: see [https://jira.nuxeo.com/browse/NXP-13616](https://jira.nuxeo.com/browse/NXP-13616).

## Noteworthy

### CMIS Join

If you use CMIS Join operator in CMISQL queries, you need to switch the way CMIS queries are transformed. To re-enable the previous mode allowing JOINs and using VCS, set the following property in nuxeo.conf:

```
org.nuxeo.cmis.joins=true
```

### Multi-Tenant

If you use multi-tenant, you should pay attention to [https://jira.nuxeo.com/browse/NXP-13724](https://jira.nuxeo.com/browse/NXP-13724)

### Virtual Navigation

The Multi-navigation view that came with Virtual Navigation (to add new tabs beside the tree) has been moved to CAP. See [https://jira.nuxeo.com/browse/NXP-15242](https://jira.nuxeo.com/browse/NXP-15242) for details. ## Fast Track Versions Upgrade Notes

The Fast Track per Fast Track upgrade notes path is still available below:

- 5.8 -> 5.9.1: [JIRA](https://jira.nuxeo.com/issues/?jql=project%20in%20%28NXP%29%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20%3D%20%225.9.1%22%20AND%20%28%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY%29%20ORDER%20BY%20component%20DESC%2C%20key%20DESC) - [PDF](https://docs.hyland.com/access?ft:originId=nuxeo_assets_admindoc_60_upgrade-from-58-to-60_UpgradeNotes-NuxeoPlatform5.9.1)
- 5.9.1 -> 5.9.2: [JIRA](https://jira.nuxeo.com/issues/?jql=project%20in%20%28NXP%29%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20%3D%20%225.9.2%20%22%20AND%20%28%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY%29%20ORDER%20BY%20component%20DESC%2C%20key%20DESC) - [PDF](https://docs.hyland.com/access?ft:originId=nuxeo_assets_admindoc_60_upgrade-from-58-to-60_UpgradeNotes-NuxeoPlatform5.9.2)
- 5.9.2 -> 5.9.3: [JIRA](https://jira.nuxeo.com/issues/?jql=project%20in%20%28NXP%29%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20%3D%20%225.9.3%22%20AND%20%28%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY%29%20ORDER%20BY%20component%20DESC%2C%20key%20DESC) - [PDF](https://docs.hyland.com/access?ft:originId=nuxeo_assets_admindoc_60_upgrade-from-58-to-60_UpgradeNotes-NuxeoPlatform5.9.3)
- 5.9.3 -> 5.9.4: [JIRA](https://jira.nuxeo.com/issues/?jql=project%20in%20%28NXP%29%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20%3D%20%225.9.4%22%20AND%20%28%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY%29%20ORDER%20BY%20component%20DESC%2C%20key%20DESC) - [PDF](https://docs.hyland.com/access?ft:originId=nuxeo_assets_admindoc_60_upgrade-from-58-to-60_UpgradeNotes-NuxeoPlatform5.9.4)
- 5.9.4 -> 5.9.5: [JIRA](https://jira.nuxeo.com/issues/?jql=project%20in%20%28NXP%29%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20%3D%20%225.9.5%22%20AND%20%28%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY%29%20ORDER%20BY%20component%20DESC%2C%20key%20DESC) - [PDF](https://docs.hyland.com/access?ft:originId=nuxeo_assets_admindoc_60_upgrade-from-58-to-60_UpgradeNotes-NuxeoPlatform5.9.5)
- 5.9.5 -> 6.0: [JIRA](https://jira.nuxeo.com/issues/?jql=project%20in%20%28NXP%29%20AND%20resolution%20%3D%20Fixed%20AND%20fixVersion%20%3D%20%226.0%22%20AND%20%28%22Impact%20type%22%20%3D%20%22API%20change%22%20OR%20%22Upgrade%20notes%22%20is%20not%20EMPTY%29%20ORDER%20BY%20component%20DESC%2C%20key%20DESC)

You may also want to have a look at the release notes:

- [5.9.1 release notes](http://nuxeo.github.io/releasenotes/5.9.1/index.html)
- [5.9.2 release notes](http://nuxeo.github.io/releasenotes/5.9.2/index.html)
- [5.9.3 release notes](http://nuxeo.github.io/releasenotes/5.9.3/index.html)
- [5.9.4 release notes](http://nuxeo.github.io/releasenotes/5.9.4/index.html)
- [5.9.5 release notes](http://nuxeo.github.io/releasenotes/5.9.5/)

**Related Documentation**

- [Nuxeo Platform 6.0 Packaging Changes and Deprecations](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_nuxeo-platform-60-packaging-changes-and-deprecations_index)
- [Upgrade to JSF2](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrade-to-jsf2_index)
- [Upgrading the Nuxeo Platform](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_upgrading-the-nuxeo-platform_index)
- [Studio Project Specific Upgrade Instructions](https://docs.hyland.com/access?ft:originId=nuxeo_studio_specific-upgrade-instructions_index)
