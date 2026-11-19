---
"ft:title": "Nuxeo Datadog Reporter"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2019"
"ft:locale": "en-US"
"ArchiveStatus": "Archived"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-datadog-reporter_index"
---
<!-- source: nxdoc\1010\nuxeo-datadog-reporter\index.html -->

The [Nuxeo Datadog Reporter addon](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-datadog-reporter) allows to report all the Nuxeo metrics to [Datadog](https://www.datadoghq.com/), a SaaS platform to collect your metrics.

## Installation / Configuration

1. This addon requires no specific installation steps. It can be installed like any other package with [nuxeoctl command line](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installing-a-new-package-on-your-instance_index) or [from the Marketplace](https://connect.nuxeo.com/nuxeo/site/marketplace).
2. Then add your Datadog API key in [nuxeo.conf](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_configuration-parameters-index-nuxeoconf_index):

    Configuration

        # Datadog API_KEY
        datadog.apikey=YOUR_OWN_API_KEY

        # HOSTNAME for the machine used in Datadog
        datadog.host=myspecialhost.com

        # Optional: interval in seconds for reports to be sent to Datadog
        # datadog.pollinterval=10


## Exploring Metrics in Datadog

After starting Nuxeo, you should be able to explore your host's metrics :

<img src="images/datadog_metrics_explorer.png" alt="image" width="500">
