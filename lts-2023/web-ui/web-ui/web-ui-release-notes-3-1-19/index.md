---
"ft:title": "Version 3.1.19"
"ft:originId": "nuxeo_nxdoc_2023_web-ui-release-notes-3-1-19_index"
---
<!-- source: nxdoc\2023\web-ui-release-notes-3-1-19\index.html -->

!!! Tip
    **Release Notes:** This page mentions what's new. Refer to the [upgrade notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_web-ui-upgrade-notes_index) to transition to this version.


## What’s New in Web UI for LTS 2023 (Version 3.1.19)

**Accessibility enhancements** -

- The main navigation drawer list and its items are now highly accessible via keyboard navigation.
- Color contrast improvements on WebUI elements as per WCAG standards have been applied to headers, instructions, and actionable components by modifying opacity and color. Minor updates are planned for the next release.

    - Regular text: Contrast ratio of 4.5:1
    - Large-Scale Text: Contrast ratio of 3:1
    - User Interface Components: Contrast ratio of 3:1

- Tables are now identified for screen readers. All tables in the Nuxeo Web UI now have single indicators to identify each table, improving intermediate and advanced screen reader proficiency. This means that screen readers will be able to identify tables every time they access them.
- The “Details" accordion under "View" tab, is now accessible via keyboard navigation and screen readers.
- Fixed A11y test failures in GitHub Actions to ensure ongoing compliance with accessibility standards.

    **Open Issues**

    - The date picker overlay presents accessibility issues for tab navigation and screen readers, which are currently being addressed.
    - Keyboard navigation has been improved for certain sections of the Recently Viewed menu. However, the logical sequence is still unclear. This issue is being addressed.
    - The Create button's keyboard navigation is not logical and will be improved.
    - Currently, the keyboard navigation to reach the "Create" button is neither logical nor intuitive and will be improved.
    - The color contrast of the sort arrow icons in certain tables is incorrect and will be corrected.
    - There is still work to be done to standardize all the tables available in the application.

- Three official accessibility audits were conducted to determine the level of accessibility of WebUI for 2025. More updates regarding accessibility will be available in future releases.
- The audits were conducted in Windows and macOS.
- Primary browsers supported:

    - VoiceOver + Chrome
    - NVDA + Chrome

- Questions? [[email protected]](https://doc.nuxeo.com/cdn-cgi/l/email-protection#127371717761617b707b7e7b666b527a6b7e737c763c717d7f)

**Security and vulnerability fixes** –

- Fixed Lodash vulnerability flagged by Veracode by upgrading Lodash, Workbox CLI, and Service Worker to secure, compatible versions.
- Fixed tar-fs vulnerability flagged by Veracode by overriding ws and tar-fs to secure versions.
- Fixed Braces vulnerability flagged by Veracode by Bumping gulp to version 5.0.0
- Upgraded path-to-regexp in @nuxeo/page.js, made required code adjustments, published the new version, and integrated it into WebUI to mitigate the vulnerability.

### Other Noteworthy Changes

- Fixed nuxeo-dropzone to support multiple file uploads without overwriting previous files.<br>
