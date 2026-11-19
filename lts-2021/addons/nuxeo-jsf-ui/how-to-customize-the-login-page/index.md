---
"ft:title": "HOWTO: Customize the Login Page - JSF UI"
"ft:originId": "nuxeo_nxdoc_2021_how-to-customize-the-login-page_index"
---
<!-- source: nxdoc\2021\how-to-customize-the-login-page\index.html -->

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


The basic customization can be made by extending the service `org.nuxeo.ecm.platform.ui.web.auth.service.PluggableAuthenticationService` for the point [`loginScreen`](https://explorer.nuxeo.com/nuxeo/site/distribution/latest/viewExtensionPoint/org.nuxeo.ecm.platform.ui.web.auth.service.PluggableAuthenticationService--loginScreen).

This point allows you to configure the Login Screen : header, footer, styles, openid providers ... The variable `${org.nuxeo.ecm.contextPath}` can be used to avoid hardcoding the default application path (/nuxeo).

Let's create the component `org.nuxeo.sample.loginPage`.

src/main/resources/OSGI-INF/login-contribution.xml

```
<component name="org.nuxeo.sample.loginPage">
  <extension target="org.nuxeo.ecm.platform.ui.web.auth.service.PluggableAuthenticationService" point="loginScreen">
    <loginScreenConfig>
      <bodyBackgroundStyle>url("${org.nuxeo.ecm.contextPath}/img/newBackground.jpg") 0px 0px no-repeat #000</bodyBackgroundStyle>
      <disableBackgroundSizeCover>false</disableBackgroundSizeCover>
      <videos loop="false" muted="true">
        <video src="//media.nuxeo.com/videos/login_8_10.webm" type="video/webm" />
        <video src="//media.nuxeo.com/videos/login_8_10.mp4" type="video/mp4" />
      </videos>
      <headerStyle></headerStyle>
      <footerStyle></footerStyle>
      <loginBoxBackgroundStyle>url("${org.nuxeo.ecm.contextPath}/img/newLoginBox.jpg") 0 0 no-repeat #ff0000</loginBoxBackgroundStyle>
      <loginBoxWidth>400px</loginBoxWidth>
      <logoUrl>${org.nuxeo.ecm.contextPath}/img/newLogo.png</logoUrl>
      <logoAlt>MyCompany</logoAlt>
      <logoWidth>113</logoWidth>
      <logoHeight>20</logoHeight>
    </loginScreenConfig>
  </extension>
</component>
```

It is recommended to have several video encoded with main standards. Offering a `WEBM` and a `MP4` fallback helps you providing your video for all your users. Here is a script, using `ffmpeg` to encode any source with 2 pass encoding for a better result:

```
#!/bin/bash

IN=$1
OUT=$(echo $1 | sed 's/^\(.*\)\.[a-zA-Z0-9]*$/\1/')
SIZE=960x540

# webm 2 pass
ffmpeg -y -i $IN -f webm -threads 0 -b:v 1M -crf 22 -s $SIZE -pass 1 -an  /dev/null
ffmpeg -y -i $IN -f webm -threads 0 -b:v 1M -crf 22 -s $SIZE -pass 2 -an $OUT.webm

# mp4 2 pass
ffmpeg -y -i $IN -vcodec libx264 -f mp4 -threads 0 -b:v 1M -crf 22 -s $SIZE -pass 1 -an  /dev/null
ffmpeg -y -i $IN -vcodec libx264 -f mp4 -threads 0 -b:v 1M -crf 22 -s $SIZE -pass 2 -an $OUT.mp4
```

**Related How-Tos**

- [How to Declare the CSS and JavaScript Resources Used in Your Templates](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-declare-the-css-and-javascript-resources-used-in-your-templates_index)
- [How to Customize the Error Pages](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-customize-the-error-pages_index)
- [How-To Index](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_how-to-index_index)

**Related Documentation**

- [Theme in Developer Documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_theme_index)
- [Branding in Studio Documentation](https://docs.hyland.com/access?ft:originId=nuxeo_studio_branding_index)
- [Runtime and Component Model](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_runtime-and-component-model_index)
- [JSF UI Framework](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2021_jsf-ui-framework_index)
- [Online UI Style Guide](http://showcase.nuxeo.com/nuxeo/styleGuide/)
