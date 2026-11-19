---
"ft:title": "Performance Recommendations"
"ft:originId": "nuxeo_nxdoc_910_performance-recommendations_index"
---
<!-- source: nxdoc\910\performance-recommendations\index.html -->

Here is a non-exhaustive list of recommendations to get better performance:

- For VCS, check that common properties are set as prefetched (see [org.nuxeo.ecm.core.schema.TypeService--configuration](http://explorer.nuxeo.com/nuxeo/site/distribution/9.10/viewExtensionPoint/org.nuxeo.ecm.core.schema.TypeService--configuration) and [org.nuxeo.ecm.core.schema.TypeService--doctype](http://explorer.nuxeo.com/nuxeo/site/distribution/9.10/viewExtensionPoint/org.nuxeo.ecm.core.schema.TypeService--doctype)).
- For VCS, if you don't want to match proxies in your query, add a `AND ecm:isProxy = 0` clause.
- For VCS, if you don't use proxies at all, deactivate them at the repository level by adding inside the `<repository>` element the following:

          <proxies enabled="false"/>

- If you are doing a NXQL query that involves custom schemas you may need to add custom indexes to make the request efficient. You can trace the slow NXQL queries using [NXP-14845](https://jira.nuxeo.com/browse/NXP-14845).
- Use groups to manage ACLs. Adding a user to a group is free, but adding a user in an ACL at the document root level has a cost because optimized read ACLs need to be recomputed for all documents under the root.
- For VCS, when using Nuxeo in cluster mode, consider using [Redis VCS row cache invalidation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_nuxeo-and-redis_index).
- For VCS, if possible disable the ACL optimization and switch all page providers to Elasticsearch. Look at the [perf template](https://github.com/nuxeo/nuxeo/tree/9.10/nuxeo-distribution/nuxeo-nxr-server/src/main/resources/templates/perf).
- Disable listeners that are not used (see above perf template).
- Use BIGINT document identifier instead of default UID. This is done by adding a `<idType>sequence</idType>` in the repository contribution).
- Consider disabling the OS swapping (`sudo swapoff -a`) or try to lower the swapiness (`vm.swappiness=1`).
- Check the network latency between the application and the database.
- [Configure ImageMagick](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_installing-and-setting-up-related-software_index) to use a single thread.
- [Monitor](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_metrics-and-monitoring_index) everything, JVM, GC, VCS cache hit ratio, database, system.

**Related Documentation**

- [Managing Performance](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_managing-performance_index)
- [Metrics and Monitoring](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_metrics-and-monitoring_index)
- [Tracking the Performance of the Nuxeo Platform](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_tracking-the-performance-of-the-nuxeo-platform_index)
- [Monitoring Slow NXQL Queries](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_910_monitoring-slow-nxql-queries_index)
