---
"ft:title": "User Preferences"
"ft:originId": "nuxeo_nxdoc_2023_user-preferences_index"
---
<!-- source: nxdoc\2023\user-preferences\index.html -->

!!! Note
    This addon is deprecated since Nuxeo Platform LTS 2019.


Users can set some preferences that will be used instead of the default browser's default language and the server's time.

User preferences are easily accessible:

- from the user menu,

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/user-preferences/user-menu.png" alt="image" width="400"> -->

- from the [Home](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_user-home_index) tab.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-platform-concepts/users-preferences.png" alt="image" width="650"> -->


## Setting the Language of the Application

By default, when the user browses a web page, the language selected is the browser's default language. However, users may want to browse the content of the Nuxeo Platform in another language without having to select a language every time they log in (which was what they had to do until the version 5.6). The language also determines the formatting of dates (in the history for instance), since dates are not always formatted the same way. For instance, in English dates are written MM/dd/yyyy while in French the format is dd/MM/yyyy.

The Nuxeo Platform user interface is available in several languages. However, only English and French translations are provided by Nuxeo. Other languages are [contributions from the community](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_how-to-translate-the-nuxeo-platform_index). If some labels are not available in the wished language, the English label is automatically displayed.

**To change the language of the Nuxeo Platform interface:**

1. Click on the **Preferences** tab in the Home or on the **Preferences** item in the user menu.
2. In the **Actions** menu in the top right corner, click on **Edit locale settings**.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/user-preferences/user-preferences-actions-menu.png" alt="image" width="250"> -->

3. Select the language you want to use.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/user-preferences/user-preferences-locale-settings.png" alt="image" width="250"> -->

4. Click on **Save**. The user interface is immediately displayed in the selected language.

## Setting the Time Zone

The actions done by users on documents are tracked in the document's history, so it's easy to find who did what on a document, and when. Users can be distributed in different places and possibly in countries in different time zone. But they need to be displayed a time that is relevant to them.

By default, the user's time zone is set from the browser's time, which is the same as the computer's, the first time they log on to Nuxeo. Should the user change their computer's time zone, the time zone used by Nuxeo is not updated automatically, because the user might want to keep the previous time zone. If not, they can reset it to use the same as the browser's.

**To reset the time zone:**

1. Click on the **Preferences** tab in the Home or on the **Preferences** item in the user menu.
2. In the **Actions** menu in the top right corner, click on **Reset time zone from browser**.

    <!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/user-preferences/user-preferences-actions-menu.png" alt="image" width="250"> -->

    The time zone used on your user interface is immediately changed and all the times displayed are updated accordingly.
