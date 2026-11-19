---
"ft:title": "Web UI Release Notes"
"ft:originId": "nuxeo_nxdoc_2021_web-ui-release-notes_index"
---
<!-- source: nxdoc\2021\web-ui-release-notes\index.html -->

!!! Tip
    **Release Notes:** This page mentions what's new. Refer to the [upgrade notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-upgrade-notes_index) to transition to this version.


!!! Caution
    **NodeJS 18 Upgrade:** Starting from Web UI version `3.0.31` released in March 2024, functional tests written on top of Web UI for your projects will require to use NodeJS 18. Please refer to the [upgrade notes](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-upgrade-notes_index) for detailed information.


## Recently Released Changes

## What’s New in Web UI for LTS 2021 (Version 3.0.43)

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

- Questions? [[email protected]](https://doc.nuxeo.com/cdn-cgi/l/email-protection#aacbc9c9cfd9d9c3c8c3c6c3ded3eac2d3c6cbc4ce84c9c5c7)

**Security and vulnerability fixes** –

- Fixed Lodash vulnerability flagged by Veracode by upgrading Lodash, Workbox CLI, and Service Worker to secure, compatible versions.
- Fixed tar-fs vulnerability flagged by Veracode by overriding ws and tar-fs to secure versions.
- Fixed Braces vulnerability flagged by Veracode by Bumping gulp to version 5.0.0
- Upgraded path-to-regexp in @nuxeo/page.js, made required code adjustments, published the new version, and integrated it into WebUI to mitigate the vulnerability.

### Other Noteworthy Changes

- Fixed nuxeo-dropzone to support multiple file uploads without overwriting previous files.<br>

## Previous Release Notes

<!--
| [Web UI 3.0.43](/nxdoc/2021/web-ui-release-notes-3-0-43/)                  | Accessibility fixes for phase one and Veracode Vulnerability fixes for WebUI and bugfix release     |
-->

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Version</th>
<th>Summary</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-42_index">Web UI 3.0.42</a></td>
<td>Accessibility and Veracode Vulnerability fixes for WebUI and bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-41_index">Web UI 3.0.41</a></td>
<td>Quill RTL Support for WebUI, WEB UI Improvement and bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-40_index">Web UI 3.0.40</a></td>
<td>RTL Support for WebUI, CSP changes and bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-39_index">Web UI 3.0.39</a></td>
<td>CSP changes and improvements release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-38_index">Web UI 3.0.38</a></td>
<td>Improvements and bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-37_index">Web UI 3.0.37</a></td>
<td>Security and bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-36_index">Web UI 3.0.36</a></td>
<td>Security and bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-35_index">Web UI 3.0.35</a></td>
<td>Display the document creation button on all mobile devices</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-34_index">Web UI 3.0.34</a></td>
<td>Saved searches can be restored and executed when using vocabularies with multiple levels, ellipsis and tooltips prevent long labels from being cut off in selection</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-33_index">Web UI 3.0.33</a></td>
<td>Security and bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-32_index">Web UI 3.0.32</a></td>
<td>Accessibility improvements and bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-31_index">Web UI 3.0.31</a></td>
<td>NodeJS18 upgrade, accessibility improvements and bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-30_index">Web UI 3.0.30</a></td>
<td>Polymer version upgrade, accessibility improvements and bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-29_index">Web UI 3.0.29</a></td>
<td>Bugfix and accessibility improvements release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-28_index">Web UI 3.0.28</a></td>
<td>Accessibility improvements</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-27_index">Web UI 3.0.27</a></td>
<td>UI elements keep track of protected properties when a document goes under retention</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-25_index">Web UI 3.0.25</a></td>
<td>Bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-24_index">Web UI 3.0.24</a></td>
<td>Bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-23_index">Web UI 3.0.23</a></td>
<td>Bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-22_index">Web UI 3.0.22</a></td>
<td>Bugfix and Accessibility improvements release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-21_index">Web UI 3.0.21</a></td>
<td>Bugfix and Accessibility improvements release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-20_index">Web UI 3.0.20</a></td>
<td>Additional flexibility for data table configuration</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-19_index">Web UI 3.0.19</a></td>
<td>Differentiate views from downloads in the activity and audit (general availability).</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-18_index">Web UI 3.0.18</a></td>
<td>Differentiate views from downloads in the activity and audit (beta).</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-17_index">Web UI 3.0.17</a></td>
<td>Accessibility improvements around contrast and screen reader usage</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-16_index">Web UI 3.0.16</a></td>
<td>Accessibility improvements around name, role, value</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-15_index">Web UI 3.0.15</a></td>
<td>Bulk actions - unselect some, accessibility improvements</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-14_index">Web UI 3.0.14</a></td>
<td>Bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-13_index">Web UI 3.0.13</a></td>
<td>Bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-12_index">Web UI 3.0.12</a></td>
<td>Bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-11_index">Web UI 3.0.11</a></td>
<td>Option to append values when bulk editing</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-10_index">Web UI 3.0.10</a></td>
<td>Search and browse documents across multiple repositories</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-9_index">Web UI 3.0.9</a></td>
<td>Bulk edit large sets of documents</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-8_index">Web UI 3.0.8</a></td>
<td>Bugfix release</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-7_index">Web UI 3.0.7</a></td>
<td>Improvements to the bulk actions</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-6_index">Web UI 3.0.6</a></td>
<td>Select all documents and trigger bulk actions on them</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_web-ui-release-notes-3-0-0-to-3-0-5_index">Web UI 3.0.0 to 3.0.5</a></td>
<td>Upload experience for Large Files, audit entries improvements and more</td>
</tr>
</tbody>
</table>
