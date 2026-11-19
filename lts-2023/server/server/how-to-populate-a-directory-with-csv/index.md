---
"ft:title": "HOWTO: Populate a Directory With a CSV File"
"ft:originId": "nuxeo_nxdoc_2023_how-to-populate-a-directory-with-csv_index"
---
<!-- source: nxdoc\2023\how-to-populate-a-directory-with-csv\index.html -->

Nuxeo Platform allows you to upload a CSV file through Automation to populate a directory.

This could be used to load directory entries while Nuxeo is running.

1. Prepare a CSV file representing the data you want to load, let's name it `data.csv`.<br> For example, on a vocabulary, the content should look like below:

        id, label, obsolete, ordering
        1,A,0,1
        2,B,0,2

2. Now you can use cURL to post this file along with the automation parameters to `Directory.LoadFromCSV`:

        curl -XPOST -u Administrator:Administrator -F request='{"params":{"directoryName":"DIRECTORY_NAME", "dataLoadingPolicy":"skip_duplicate"}, "context":{}}' -F '[email protected]' http://NUXEO_SERVER/nuxeo/site/automation/Directory.LoadFromCSV

    We used the `skip_duplicated` in order to not corrupt existing data, there're [other policies](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_data-lists-and-directories_index).


**Related Howtos**

- [HOWTO: Add a New Vocabulary](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-add-a-new-vocabulary_index)
- [HOWTO: Translate the Nuxeo Platform](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_how-to-translate-the-nuxeo-platform_index)

**Related Documentation**

- [Data Lists and Directories](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_data-lists-and-directories_index)
