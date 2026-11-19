---
"ft:title": "Branding"
"ft:originId": "nuxeo_studio_branding_index"
---
<!-- source: studio\branding\index.html -->

The branding menu manages the display of the login page of an application.

<img src="../images/branding-studio-menu.png" alt="image" width="600">

To configure the login page of your application:

1. In **Configuration**, go to the **Branding** menu.
2. Click on the **New** button.
3. Enter the name of your branding in **Feature ID**.
4. Click **OK**.

Each Studio application can only display one login page, therefore only one login page branding per application can be created.

!!! Tip
    **disabling a feature:** To disable a feature, click on the toggle button at the top-right of your screen.

    <img src="../images/toggle-branding.png" alt="image" width="150">


## Selecting a Background

The background of your login page can be customized with your brand colors, pictures and videos.

For their login page background image, most of our customers choose either:

- A picture covering all the screen, this is the strategy chosen by Nuxeo.
- A logo with a transparent background and a background color.

!!! Caution
    While selecting your background, make sure to use light files to ensure a quick display to your users.


### Image

1. In Background Image, click on **Select Resources**.
2. Indicate if the background covers all the screen (with CSS3/recent browsers).
3. If not, define how the image should be displayed using pixels or the position attribute.
4. Pick a color to be displayed if the background image is too small to cover all the screen.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Before</th>
<th>Studio Configuration</th>
<th>After</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/branding_picture_nuxeo.png" alt="" width="300"></td>
<td><img src="../images/login_customization.png" alt="" width="300"></td>
<td><img src="../images/branding_picture.png" alt="" width="300"></td>
</tr>
</tbody>
</table>

### Video

1. Select a background video.
2. In `Background Video URLs / MIME Type`, click **Add**.
3. Enter the URLs and MIME Types of your video.
4. Define the options for the video, such as looping or muting the video.

!!! Tip
    **URLs and MIME types:** MIME Types enable browsers to process your content by identifying its format. While entering options for your video, keep in mind that depending on browsers, supported formats differ.


## Customizing the Login Box

### Selecting a Logo

The logo defined here will only be displayed on your login page, but won't be defined as your application logo.

1. In the Login Logo section, click **Select Resources** and upload the logo image.
2. Optional: Define the width and the height of the logo.
3. In Logo Alt, enter a text that can be displayed if the image cannot be shown.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Before</th>
<th>Studio Configuration</th>
<th>After</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/branding_logo.png" alt="" width="300"></td>
<td><img src="../images/branding_logo1.png" alt="" width="300"></td>
<td><img src="../images/branding_logo2.png" alt="" width="300"></td>
</tr>
</tbody>
</table>

### Selecting a Login Button Color

You can change the color of the **Log in** button.

In **Button Background Color**, enter the code of your color or click on **Pick** to select a color from the color picker.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Before</th>
<th>Studio Configuration</th>
<th>After</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/branding_logo.png" alt="" width="300"></td>
<td><img src="../images/login_box.png" alt="" width="310"></td>
<td><img src="../images/branding_logo_button.png" alt="" width="300"></td>
</tr>
</tbody>
</table>

!!! Caution
    This option must be used carefully: don't use heavy patterns that can confuse the readability. The login box style must stay simple and light to keep the login action as user-friendly as possible.


## Displaying News and Footer

To customize the login page, you can also remove the news and footer boxes.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Login page layout</th>
<th>Studio Configuration</th>
<th>After</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/login_layout.png" alt="" width="300"></td>
<td><img src="../images/login_remove_boxes.png" alt="" width="310"></td>
<td><img src="../images/login_page_no_news.png" alt="" width="300"></td>
</tr>
</tbody>
</table>

## Branding Options with JSF UI

!!! Note
    **JSF UI Deprecation:** This requires to have the JSF UI addon installed on your server that is deprecated since Nuxeo Platform LTS 2019.<br> Please refer to the [Web UI documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_web-ui_index).


If you are working with JSF UI, some branding options differ.

There are 3 steps shown by 3 tabs to brand your application:

<img src="../images/jsf_branding_tabs.png" alt="image" width="310">

- The **Main Pages** tab will let you manage the global rendering of your application
- The **Login Page** tab will let you manage the login page rendering
- The **Custom CSS** will let you define your CSS rules that will be applied on each page of Nuxeo

### Main Pages Tab

The Main Pages tab is where you will specify the main elements that define a branding: the logo, the colors and the font used by the default view in Nuxeo.

#### Changing the Logo displayed on Header

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Before</th>
<th>Studio Configuration</th>
<th>After</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/jsf_branding_logo.png" alt="" width="300"></td>
<td><img src="../images/jsf_branding_logo1.png" alt="" width="300"></td>
<td><img src="../images/jsf_branding_logo2.png" alt="" width="300"></td>
</tr>
</tbody>
</table>

#### Changing the Header and Footer

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Before</th>
<th>Studio Configuration</th>
<th>After</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/jsf_default_header_footer.png" alt="" width="300"></td>
<td><img src="../images/jsf_header_and_footer.png" alt="" width="300"></td>
<td><img src="../images/jsf_custom_header_footer.png" alt="" width="300"></td>
</tr>
</tbody>
</table>

#### Additional Branding Elements

The additional branding elements section contains all the customizable elements relative to the page contents: links colors, font family used and color of backgrounds and buttons.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th colspan="2">Studio Configuration</th>
<th>Result</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2"><img src="../images/jsf_additional_branding_elements.png" alt="" width="450"></td>
<td><img src="../images/jsf_additional_branding_custom.png" alt="" width="450"></td>
</tr>
</tbody>
</table>

### Login Page Tab

This tab will let you manage the customization of the login page view.

#### Common Changes

**Basic Studio Configuration**:

<img src="../images/jsf_login_customization.png" alt="image" width="450">

1. Select a background video or a background image. Be careful not to use an image too heavy to a quick display for the users.
2. Define the options for the video or the image, for example to mute the video or the position (in pixel or position) of the image, if you know that it will be large enough for the huge screen resolutions.
3. Or make the background cover all the screen (with CSS3 / recent browsers).
4. Pick a color that will be displayed if the background image is too small and not covering all the screen.

That's it!

Most of our customers apply the following strategies for their login page background image:

- A picture covering all the screen. This is the strategy chosen by Nuxeo.
- Or a logo with transparency as the background image, aligned on the top left (Horizontal alignment = top, Vertical alignment = left) + a background color.

With a web designer's help, you can have many other possibilities.

#### Additional Options

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Login page layout</th>
<th>Studio Configuration</th>
<th>Role</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/jsf_login_layout.png" alt="" width="300"></td>
<td><img src="../images/jsf_login_remove_boxes.png" alt="" width="310"></td>
<td>To let you customize the login screen completely, the news and footer can be removed.</td>
</tr>
<tr>
<td><img src="../images/jsf_login_box.png" alt="" width="310"></td>
<td>If you have a simple color used as the background image in the login page, you can add a color to the login box and to the button.This option must be used carefully: don&#x27;t use heavy patterns or things that will make the readability difficult or hamper the interpretation. The login box style must stay very simple and light to keep the login action as a user-friendly step.</td>
<td></td>
</tr>
</tbody>
</table>

### CSS Editor Tab

The CSS Editor is dedicated to web designers who know CSS and its syntax. It's the place to declare your new CSS rules or override existing rules that will be used into the Nuxeo main tabs: Home, Document Management and Admin Center.

!!! Tip
    Have a look at the [Nuxeo UI Style Guide](http://showcase.nuxeo.com/nuxeo/styleGuide/) to see all the existing CSS rules used by default in your platform, and understand more about readability, usability, layout design, and user experience.


#### Declaring a New CSS Class and Its Rules

You can add style classes in your widgets in [forms](https://docs.hyland.com/access?ft:originId=nuxeo_studio_form-layouts_index), [content views](https://docs.hyland.com/access?ft:originId=nuxeo_studio_content-views_index), and [tab layout](https://docs.hyland.com/access?ft:originId=nuxeo_studio_tabs_index) to manage the rendering of your elements.

Let's add a background color on a widget's container:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>1. Widget Editor</th>
<th>2. CSS Editor</th>
<th>3. Result</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/jsf_blue_background_config.png" alt="" width="300"></td>
<td><img src="../images/jsf-blue_background_style.png" alt="" width="300"></td>
<td><img src="../images/jsf_blue_background_container.png" alt="" width="300"></td>
</tr>
<tr>
<td>Define a class in the widget editor.</td>
<td>Declare your blue background in the CSS Editor.</td>
<td>Enjoy your blue container.</td>
</tr>
</tbody>
</table>

#### Overriding an Existing Rule

You want to change an existing style to fit your needs? In addition to the [Nuxeo UI Style Guide](http://showcase.nuxeo.com/nuxeo/styleGuide/) that explains the default set of CSS existing rules, you will need to use a browser's web inspector to understand what to override.

Let's display the main title of pages in pink:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>1. Inspect the existing style</th>
<th>2. Declare your new rule</th>
<th>3. See the result</th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/jsf_override_inspect.png" alt="" width="300"></td>
<td><img src="../images/jsf_disable_branding.png" alt="" width="300"></td>
<td><img src="../images/jsf_override_result.png" alt="" width="300"></td>
</tr>
<tr>
<td>The pink arrows show the main title at the top of the page, the code and its CSS declaration are at the bottom, in the web inspector. Seeing this, you will need to override the <code>default.CSS****</code> <code>h1</code> rule that contains the color declaration. You can use the parent CSS classes, underlined here in green, to have a stronger CSS selector than the default one.</td>
<td>Your rule contains three selectors: <code>.content</code>, .<code>mainFragment</code> and <code>h1</code>. That way, you&#x27;re sure that your new style will be stronger than the original style declared with only two selectors: <code>default.CSS***</code> and <code>h1</code>.</td>
<td>Your title is pink now. You can see that your new rule is displayed at the top of the default one, and the original black color value is striked, so not used anymore.</td>
</tr>
</tbody>
</table>

<!--
### Specifying the Default Branding, Disabling a Theme Branding <a id="specify" name="specify"></a>

#### Specifying a Default Branding

![](/assets/studio/branding/jsf_set_default_disable_theme.png ?w=450,border=true)

Create a new branding implies that it will be the default branding used in your application. The checkbox displayed under the Common tab will be checked by default. If you created several brandings, be sure that only one of them is checked. Your branding will be used in your application everywhere except if a [local theme configuration](/nxdoc/local-configuration/#local-theme-configuration) is set.

#### Disabling a Theme Branding

![](/assets/studio/branding/jsf_disable_branding.png ?w=450,border=true)

If you don't want to use your branding during a test you can disable your default branding without deleting it.

Just tick the **Disable theme branding** option above the tabs. The tabs and their content will be displayed under a gray overlay.
-->
