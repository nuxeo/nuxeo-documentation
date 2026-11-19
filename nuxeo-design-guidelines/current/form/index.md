---
"ft:title": "Forms"
"ft:originId": "nuxeo_design_form_index"
---
<!-- source: design\form\index.html -->

## General Guidance

A form is a group of related input controls that allows users to provide data or configure options.

Forms are used for submitting data so be as concise as possible when designing. Keep it short. Think about each field and what value the data will provide.

### Variants

Forms may be presented as dedicated pages or dialogs depending on the use case and the situation.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Form variant</th>
<th>Usage</th>
</tr>
</thead>
<tbody>
<tr>
<td>Dedicated page</td>
<td>For more complex, lengthier, or multistep requests for user input. If you need to use an accordion to dynamically expose and hide sections of related information, and if you need to use a data table.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_design_modal-dialogs_index">Dialog</a></td>
<td>Use a dialog when dealing with less than five inputs. Do not hide information in accordions or tabs, instead, you may use a <a href="https://docs.hyland.com/access?ft:originId=nuxeo_design_modal-dialogs_index">progress modal</a> to progressively disclose information.</td>
</tr>
</tbody>
</table>

## Formatting

### Anatomy

1. **Form title:** Inform users what is creating
2. **Description:** (optional) Gives more detail about what and how to fill the information requested in the form, or what the form is about.
3. **Labels:** Inform users what the corresponding input fields mean.
4. **Input fields:** Enable users to provide information. Information can be entered through a variety of different input fields ranging from text fields, checkboxes, and many other types.
5. **Placeholder text:** Hints at what goes into a field. Placeholder text is optional.
6. **Helper text:** Assists on how to fill out a field. Helper text is optional.
7. **Validation:** Ensures the data submitted by the user conforms to acceptable parameters.
8. **Actions:** Allow users to submit a form.

![image](../images/img_148.png)

## Building a Form

### Text Inputs

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><img src="../images/img_149.png" alt=""></th>
<th><img src="../images/img_150.png" alt=""></th>
</tr>
</thead>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Control</th>
<th>Usage</th>
<th>Context</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://www.webcomponents.org/element/nuxeo/nuxeo-ui-elements/elements/nuxeo-input">nuxeo-input</a></td>
<td>To display only one line of text.</td>
<td>Names, titles, emails.</td>
</tr>
<tr>
<td><a href="https://www.webcomponents.org/element/nuxeo/nuxeo-ui-elements/elements/nuxeo-textarea">nuxeo-textarea</a></td>
<td>This field grows to accommodate multiple lines of text.</td>
<td>Descriptions, comments.</td>
</tr>
</tbody>
</table>

#### Best Practices

- The first required input field in a form should receive focus on presentation to a user.
- The field widths should reflect the intended length of the content while still aligning to the responsive column.
- Make sure users can enter their information at smaller screen sizes.
- Truncate when an input is too long to be fully displayed in the field.

### Numeric Inputs

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><img src="../images/img_151.png" alt=""></th>
<th><img src="../images/img_152.png" alt=""></th>
</tr>
</thead>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Control</th>
<th>Usage</th>
<th>Context</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://www.webcomponents.org/element/nuxeo/nuxeo-ui-elements/elements/nuxeo-date-picker">nuxeo-date-picker</a></td>
<td>To select a single localized date.</td>
<td>Scheduling tasks, events, deadlines.</td>
</tr>
<tr>
<td><a href="https://www.webcomponents.org/element/nuxeo/nuxeo-ui-elements/elements/nuxeo-input">nuxeo-input type=&quot;number&quot;</a></td>
<td>To increase or decrease incremental values.</td>
<td>Order quantities.</td>
</tr>
</tbody>
</table>

### Selection Controls

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th><img src="../images/img_153.png" alt=""></th>
<th><img src="../images/img_154.png" alt=""></th>
<th><img src="../images/img_155.png" alt=""></th>
</tr>
</thead>
<tbody>
<tr>
<td><img src="../images/img_156.png" alt=""></td>
<td><img src="../images/img_157.png" alt=""></td>
<td><img src="../images/img_158.png" alt=""></td>
</tr>
</tbody>
</table>

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Control</th>
<th>Usage</th>
<th>Context</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_design_radio-button_index">Radio buttons</a></td>
<td>To select only one option from two or more choices.</td>
<td>Permissions time frame, pick file versions.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_design_checkboxes_index">Checkboxes</a></td>
<td>To select or deselect one or more choices.</td>
<td>Select search filters, add optional items.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_design_toggle_index">Toggle</a></td>
<td>To choose one of two or more binary options.</td>
<td>On/off, Show/hide.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_design_select_index">Select</a></td>
<td>To select a single item from a short list.</td>
<td>Choose permission rights, choose a saved search filter</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_design_selectivity_index">Selectivity</a></td>
<td>To select a single or multiple items, with typeahead functionality, from a long list.</td>
<td>Add tags, choose a file’s coverage or subjects.</td>
</tr>
<tr>
<td><a href="https://docs.hyland.com/access?ft:originId=nuxeo_design_file-uploader_index">File uploader</a></td>
<td>To upload/attach a file or multiple files to a form.</td>
<td>Upload file’s content, upload attachments.</td>
</tr>
</tbody>
</table>

#### Best Practices

- Radio buttons:

    - Pre-select a default option for the user; if the user selects a different option the default is deselected.
    - For null options, provide a radio button with the label “None”.

- Radio buttons and checkboxes:

    - Radio buttons and checkbox item text falls to the end of their controls.
    - When possible, arrange the checkbox and radio button groups vertically for better scannability.

- Toggles:

    - Always label toggles with the affected attribute due to accessibility constraints; color cannot be the only indicator.
    - A standalone toggle or a checkbox can be used for a single option that a user can turn on or off.
    - Toggles are very common controls in instantly updating forms, where submission is not required.

- Select and selectivity:

    - When there are more than five options to present to the user, use a select list (select or selectivity), not a checkbox or a radio button.


## Offering Help

### Tooltips

Tooltips can be very useful for providing explanatory or added information to a particular form field. However, [research suggests](https://www.nngroup.com/articles/tooltip-guidelines/) that users should not have to dig around for a tooltip to access information that’s essential for the completion of their task.

Tooltip appears on hover (desktop) and on click (tablet and mobile).

**Don’t use tooltips as catchalls for content that doesn’t fit elsewhere nor for essential information.**

![image](../images/img_159.png)

### Helper Text

Helper text appears below the input label and assists the user to provide the right information. Helper text is always available, even when the field is focused, that’s why it’s the correct choice for need-to-know information. For context or background information that is “nice to have”, use placeholder text or a tooltip.

**Don’t use helper text in place of field labels.**

![image](../images/img_160.png)

### Placeholder Text

Placeholder text provides hints or examples of what to enter (e.g. YYYY-MM-DD). Since placeholder text disappears once the user begins to input data, it should not contain crucial information. When the requested input may be unfamiliar to the user or formatting is in question, use placeholder text.

**Don’t use placeholder text to communicate complex and lengthy requirements like password requirements. Instead, use a tooltip.**

![image](../images/img_161.png)

## Designing a Form

### Spacing

Users will be confused if inputs are too close together. To ensure sufficient spacing between single form elements as well as groups of inputs, use margins, spacers, gutters, and key alignments to guide you.

**Separating inputs, actions and sections**

Vertical spacing between form sections also depends on whether the form is a dedicated page or a container. Spacing between groups should be adjusted in relation to the spacing between individual items. The vertical spacing between individual inputs is 24px with a 32px spacer before the first input and between sections.

As a general rule, we recommend a 48px spacer between the last input and the button or button group.

![image](../images/img_162.png)

### Columns

Based on research from the [Nielsen Norman Group](https://www.nngroup.com/articles/web-form-design/), we recommend single-column forms, simply because multi-column forms are more prone to misinterpretation. However, when faced with larger screen sizes and a lot of empty space, multicolumn forms may seem like a good idea. And in certain situations they are appropriate.

If you would like to create a multicolumn form, the number of columns should depend on the number of input controls on the page, their relationship to one another, and the screen size of the product window.

Always use common sense to group related fields horizontally. Two to three inputs on a single line will not cause problems if they logically belong together (for example [first name][mi] [last name], [city][state/province] [zip code]).

### Validation and Errors

**Error messaging**

Error messaging can help the user to understand the problem and how to fix it. First, inform the user what has happened, then provide guidance on the next steps or possible solutions. [Inline notifications](https://docs.hyland.com/access?ft:originId=nuxeo_design_notification_index) can be used to state the general problem with the users' input.

### Button Placement

On non-modal or in-page forms, align single buttons or [Secondary/Primary button groups](https://docs.hyland.com/access?ft:originId=nuxeo_design_buttons_index) to the right. Buttons should align with the form controls regardless of the user‘s window width. This position conveys the “next step” intention.
