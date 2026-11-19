---
"ft:title": "LTS 2021.63 / LTS 2021-HF63"
"ft:originId": "nuxeo_nxdoc_2021_nuxeo-server-release-notes-2021-63_index"
---
<!-- source: nxdoc\2021\nuxeo-server-release-notes-2021-63\index.html -->

## What's New in LTS 2021.63 / LTS 2021-HF63

### Remove Mobile Banner From Login Page

The mobile banner has been removed from the login page and all the JSF UI pages, since the mobile apps are no more maintained.

### Catch ArithmeticException in Video Converter

Video conversion is now skipped if the height of the video is not known

### CSP Errors Shows on Login Page

There are no more Content Security Policy (CSP) errors on the login page with a stricter CSP not allowing inline scripts.

### Fix Being Able to Create User With Empty Password

The REST API doesn't allow anymore to create a user with an empty password.

### Page Provider Does Not Escape Quote in Term Aggregate Value

Quotes are now escaped when running bulk action on term aggregate value that contain them
