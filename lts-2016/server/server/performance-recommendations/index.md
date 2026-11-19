---
"ft:title": "Performance Recommendations"
"ft:originId": "nuxeo_nxdoc_810_performance-recommendations_index"
---
<!-- source: nxdoc\810\performance-recommendations\index.html -->

Here is a non-exhaustive list of recommendations to get better performance from your VCS configuration:

- Check that common properties are set as prefetched (see [org.nuxeo.ecm.core.schema.TypeService--configuration](http://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewExtensionPoint/org.nuxeo.ecm.core.schema.TypeService--configuration) and [org.nuxeo.ecm.core.schema.TypeService--doctype](http://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewExtensionPoint/org.nuxeo.ecm.core.schema.TypeService--doctype)).
- If you don't want to match proxies in your query, add a `AND ecm:isProxy = 0` clause.
- If you don't use proxies at all, deactivate them at the repository level by adding inside the `<repository>` element the following:

          <proxies enabled="false"/>

- If you are doing a NXQL query that involves custom schemas you may need to add custom indexes to make the request efficient. You can trace the slow NXQL queries using [NXP-14845](https://jira.nuxeo.com/browse/NXP-14845).
- Use groups to manage ACLs. Adding a user to a group is free, but adding a user in an ACL at the document root level has a cost because optimized read ACLs need to be recomputed for all documents under the root.
- When using Nuxeo in cluster mode, consider using [Redis VCS row cache invalidation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_nuxeo-and-redis_index).
- Consider disabling the OS swapping (`sudo swapoff -a`) or try to lower the swapiness (`vm.swappiness=1`).
- Check the network latency between the application and the database.
- [Configure ImageMagick](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_installing-and-setting-up-related-software_index) to use a single thread.
- [Monitor](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_metrics-and-monitoring_index) everything, JVM, GC, VCS cache hit ratio, database, system.

**Related Documentation**

- [Managing Performance](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_managing-performance_index)
- [Metrics and Monitoring](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_metrics-and-monitoring_index)
- [Tracking the Performance of the Nuxeo Platform](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_tracking-the-performance-of-the-nuxeo-platform_index)
- [Monitoring Slow NXQL Queries](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_810_monitoring-slow-nxql-queries_index)
