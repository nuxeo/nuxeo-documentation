---
"ft:title": "Workflow Task Layout"
"ft:originId": "nuxeo_client-apps_workflow-task-layout_index"
---
<!-- source: client-apps\workflow-task-layout\index.html -->

!!! Caution
    The Nuxeo Mobile application is deprecated.


## Layout Format

The format of the layout is simply a `JSON` object with the list of widgets for a given task.

A widget consists of:

- a label;
- a field;
- a type;
- a set of properties.

```
{
   "name": "layout-name",
   "layout": [
       {
           "metadata": [
               {
                   "label": "A label", // the label to be displayed for the field
                   "field": "field", // the variable name of the task
                   "type": "text", // the widget type
                   "properties": { // a set of properties configuring the widget
                       "prop1": "value1",
                       "prop2": "value2",
                       ...
                   }
               }
           ]
       },
       ...
   ]
}
```

The important part is the `layout` object, `name` is not used yet.

!!! Tip
    To discover how this task layout can be used, follow the [HOWTO: Customize Nuxeo Mobile Workflow Tasks Layout](https://docs.hyland.com/access?ft:originId=nuxeo_client-apps_how-to-customize-nuxeo-mobile-workflow-tasks-layout_index)


## Widget Types

### Text

The `text` widget displays a single-line text input.

**Type**

`text`

**Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Default</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>placeholder</strong></td>
<td><code>string</code></td>
<td>The placeholder text of the text input</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>readonly</strong></td>
<td><code>boolean</code></td>
<td>Whether the text input is read-only or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>required</strong></td>
<td><code>boolean</code></td>
<td>Whether the text input is required or not</td>
<td><code>false</code></td>
</tr>
</tbody>
</table>

**Sample**

```
{
    "label": "Text field",
    "field": "var_text",
    "type": "text",
    "properties": {
        "placeholder": "a default placeholder",
        "readonly": false,
        "required": true
    }
}
```

### Textarea

The `textarea` widget displays a multiline text input.

**Type**

`textarea`

**Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Default</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>placeholder</strong></td>
<td><code>string</code></td>
<td>The placeholder text of the text input</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>readonly</strong></td>
<td><code>boolean</code></td>
<td>Whether the text input is read-only or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>required</strong></td>
<td><code>boolean</code></td>
<td>Whether the text input is required or not</td>
<td><code>false</code></td>
</tr>
</tbody>
</table>

**Sample**

```
{
    "label": "Textarea field",
    "field": "var_textarea",
    "type": "textarea",
    "properties": {
        "placeholder": "a textarea placeholder",
        "readonly": false,
        "required": false
    }
}
```

### HTML Text

The `htmltext` widget displays text rendered as HTML. This widget does not support editing.

**Type**

`htmltext`

**Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Default</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>minHeight</strong></td>
<td><code>integer</code></td>
<td>The minimum height of the widget</td>
<td>16</td>
</tr>
</tbody>
</table>

**Sample**

```
{
    "label": "HTML text field",
    "field": "var_htmltext",
    "type": "htmltext",
    "properties": {
        "minHeight": 32
    }
}
```

### Integer

The `integer` widget displays a single-line text input supporting only integer values.

**Type**

`integer`

**Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Default</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>placeholder</strong></td>
<td><code>string</code></td>
<td>The placeholder text of the text input</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>readonly</strong></td>
<td><code>boolean</code></td>
<td>Whether the text input is read-only or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>required</strong></td>
<td><code>boolean</code></td>
<td>Whether the text input is required or not</td>
<td><code>false</code></td>
</tr>
</tbody>
</table>

**Sample**

```
{
    "label": "Integer field",
    "field": "var_integer",
    "type": "integer",
    "properties": {
        "readonly": true
    }
}
```

### Double

The `double` widget displays a single-line text input supporting number values.

**Type**

`double`

**Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Default</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>placeholder</strong></td>
<td><code>string</code></td>
<td>The placeholder text of the text input</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>readonly</strong></td>
<td><code>boolean</code></td>
<td>Whether the text input is read-only or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>required</strong></td>
<td><code>boolean</code></td>
<td>Whether the text input is required or not</td>
<td><code>false</code></td>
</tr>
</tbody>
</table>

**Sample**

```
{
    "label": "Double field",
    "field": "var_double",
    "type": "double",
    "properties": {
        "placeholder": "a double placeholder",
        "readonly": false,
        "required": true
    }
}
```

### Boolean

The `boolean` widget displays a switch.

**Type**

`boolean`

**Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Default</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>readonly</strong></td>
<td><code>boolean</code></td>
<td>Whether the switch is disabled or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>required</strong></td>
<td><code>boolean</code></td>
<td>Whether the switch is required or not</td>
<td><code>false</code></td>
</tr>
</tbody>
</table>

**Sample**

```
{
    "label": "Boolean field",
    "field": "var_boolean",
    "type": "boolean",
    "properties": {
        "readonly": false,
        "required": true
    }
}
```

### Date

The `date` widget allows to select a date. Selected date, or the placeholder, is displayed. Tapping on it displays a date picker.

**Type**

`date`

**Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Default</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>placeholder</strong></td>
<td><code>string</code></td>
<td>The placeholder text of the text input</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>readonly</strong></td>
<td><code>boolean</code></td>
<td>Whether the date selection is available or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>required</strong></td>
<td><code>boolean</code></td>
<td>Whether the date selection is required or not</td>
<td><code>false</code></td>
</tr>
</tbody>
</table>

**Sample**

```
{
    "label": "Date field",
    "field": "var_date",
    "type": "date",
    "properties": {
        "placeholder": "Select a date...",
        "readonly": false,
        "required": true
    }
}
```

### User

The `user` widget allows to select one or more users. Selected users, or the placeholder, are displayed. Tapping on it displays a modal to search and select users.

**Type**

`user`

**Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Default</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>multivalued</strong></td>
<td><code>boolean</code></td>
<td>Whether multiple users can be selected or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>placeholder</strong></td>
<td><code>string</code></td>
<td>The placeholder text of the text input</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>readonly</strong></td>
<td><code>boolean</code></td>
<td>Whether the users selection is available or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>required</strong></td>
<td><code>boolean</code></td>
<td>Whether the users selection is required or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>selectedTitle</strong></td>
<td><code>string</code></td>
<td>Title displayed in the modal before the selected users</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>suggestionPlaceholder</strong></td>
<td><code>string</code></td>
<td>The placeholder text of the search input when searching for users</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>type</strong></td>
<td><code>string</code></td>
<td>The type of suggestion: <br><code>suggest</code>: suggest users based on user input<br><code>suggestAll</code>: suggest users based on user input but initially display all users<br><code>select</code>: all users displayed, no suggestion available</td>
<td><code>suggest</code></td>
</tr>
</tbody>
</table>

**Sample**

```
{
    "label": "Users field",
    "field": "var_users",
    "type": "user",
    "properties": {
        "multivalued": true,
        "placeholder": "Select users",
        "required": true,
        "type": "suggest"
    }
}
```

### Group

The `group` widget allows to select one or more groups. Selected groups, or the placeholder, are displayed. Tapping on it displays a modal to search and select groups.

**Type**

`group`

**Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Default</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>multivalued</strong></td>
<td><code>boolean</code></td>
<td>Whether multiple groups can be selected or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>placeholder</strong></td>
<td><code>string</code></td>
<td>The placeholder text of the text input</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>readonly</strong></td>
<td><code>boolean</code></td>
<td>Whether the groups selection is available or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>required</strong></td>
<td><code>boolean</code></td>
<td>Whether the groups selection is required or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>selectedTitle</strong></td>
<td><code>string</code></td>
<td>Title displayed in the modal before the selected groups</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>suggestionPlaceholder</strong></td>
<td><code>string</code></td>
<td>The placeholder text of the search input when searching for groups</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>type</strong></td>
<td><code>string</code></td>
<td>The type of suggestion: <br><code>suggest</code>: suggest groups based on user input<br><code>suggestAll</code>: suggest groups based on user input but initially display all groups<br><code>select</code>: all groups displayed, no suggestion available</td>
<td><code>suggest</code></td>
</tr>
</tbody>
</table>

**Sample**

```
{
    "label": "Group field",
    "field": "var_group",
    "type": "user",
    "properties": {
        "multivalued": false,
        "placeholder": "Select a group",
        "required": true,
        "selectedTitle": "Selected group:",
        "suggestionPlaceholder": "Search for a group...",
        "type": "suggestAll"
    }
}
```

### User and Group

The `usergroup` widget allows to select one or more users and groups. Selected users and groups, or the placeholder, are displayed. Tapping on it displays a modal to search and select users and groups.

**Type**

`usergroup`

**Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Default</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>multivalued</strong></td>
<td><code>boolean</code></td>
<td>Whether multiple users and groups can be selected or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>placeholder</strong></td>
<td><code>string</code></td>
<td>The placeholder text of the text input</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>readonly</strong></td>
<td><code>boolean</code></td>
<td>Whether the users and groups selection is available or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>required</strong></td>
<td><code>boolean</code></td>
<td>Whether the users and groups selection is required or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>selectedTitle</strong></td>
<td><code>string</code></td>
<td>Title displayed in the modal before the selected users and groups</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>suggestionPlaceholder</strong></td>
<td><code>string</code></td>
<td>The placeholder text of the search input when searching for users and groups</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>type</strong></td>
<td><code>string</code></td>
<td>The type of suggestion: <br><code>suggest</code>: suggest users and groups based on user input<br><code>suggestAll</code>: suggest users and groups based on user input but initially display all users and groups<br><code>select</code>: all users and groups displayed, no suggestion available</td>
<td><code>suggest</code></td>
</tr>
</tbody>
</table>

**Sample**

```
{
    "label": "Users and Groups field",
    "field": "var_usersandgroups",
    "type": "user",
    "properties": {
        "multivalued": true,
        "placeholder": "Select users and groups",
        "required": false,
        "selectedTitle": "You have selected the following users and groups:",
        "suggestionPlaceholder": "Search for some users and groups...",
        "type": "suggest"
    }
}
```

### Directory

The `directory` widget allows to select one or more entries from a directory. Selected entries, or the placeholder, are displayed. Tapping on it displays a modal to search and select directory entries.

**Type**

`directory`

**Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Default</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>dbl10n</strong></td>
<td><code>boolean</code></td>
<td>Whether translations are stored in the directory or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>directoryName</strong></td>
<td><code>string</code></td>
<td>The directory name</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>hierarchical</strong></td>
<td><code>boolean</code></td>
<td>Whether the directory is hierarchical or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>lang</strong></td>
<td><code>string</code></td>
<td>The language used for translations</td>
<td>The phone language</td>
</tr>
<tr>
<td><strong>localize</strong></td>
<td><code>boolean</code></td>
<td>Whether the translations are stored in <code>messages*.properties</code> or not</td>
<td><code>true</code></td>
</tr>
<tr>
<td><strong>multivalued</strong></td>
<td><code>boolean</code></td>
<td>Whether multiple directory entries can be selected or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>placeholder</strong></td>
<td><code>string</code></td>
<td>The placeholder text of the text input</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>readonly</strong></td>
<td><code>boolean</code></td>
<td>Whether the directory entries selection is available or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>required</strong></td>
<td><code>boolean</code></td>
<td>Whether the directory entries selection is required or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>selectedTitle</strong></td>
<td><code>string</code></td>
<td>Title displayed in the modal before the selected directory entries</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>suggestionPlaceholder</strong></td>
<td><code>string</code></td>
<td>The placeholder text of the search input when searching for directory entries</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>type</strong></td>
<td><code>string</code></td>
<td>The type of suggestion: <br><code>suggest</code>: suggest directory entries based on user input<br><code>suggestAll</code>: suggest directory entries based on user input but initially display all directory entries<br><code>select</code>: all directory entries displayed, no suggestion available</td>
<td><code>suggest</code></td>
</tr>
</tbody>
</table>

**Sample**

```
{
    "label": "Users and Groups field",
    "field": "var_nature",
    "type": "user",
    "properties": {
        "dbl10n": false,
        "directoryName": "nature",
        "placeholder": "The nature",
        "multivalued": false,
        "required": true,
        "suggestionPlaceholder": "Select a nature...",
        "type": "suggest"
    }
}
```

### Document

The `document` widget allows to select one or more documents. Selected documents, or the placeholder, are displayed. Tapping on it displays a modal to search and select documents.

**Type**

`document`

**Properties**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Description</th>
<th>Default</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>multivalued</strong></td>
<td><code>boolean</code></td>
<td>Whether multiple documents can be selected or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>pageProviderName</strong></td>
<td><code>string</code></td>
<td>The page provider name used to query documents</td>
<td><code>DEFAULT_DOCUMENT_SUGGESTION</code></td>
</tr>
<tr>
<td><strong>placeholder</strong></td>
<td><code>string</code></td>
<td>The placeholder text of the text input</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>readonly</strong></td>
<td><code>boolean</code></td>
<td>Whether documents selection is available or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>required</strong></td>
<td><code>boolean</code></td>
<td>Whether the documents selection is required or not</td>
<td><code>false</code></td>
</tr>
<tr>
<td><strong>selectedTitle</strong></td>
<td><code>string</code></td>
<td>Title displayed in the modal before the selected documents</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>suggestionPlaceholder</strong></td>
<td><code>string</code></td>
<td>The placeholder text of the search input when searching for documents</td>
<td>N/A</td>
</tr>
<tr>
<td><strong>type</strong></td>
<td><code>string</code></td>
<td>The type of suggestion: <br><code>suggest</code>: suggest documents based on user input<br><code>suggestAll</code>: suggest documents based on user input but initially display all documents<br><code>select</code>: all documents displayed, no suggestion available</td>
<td><code>suggest</code></td>
</tr>
</tbody>
</table>

**Sample**

```
{
    "label": "Documents field",
    "field": "var_documents",
    "type": "document",
    "properties": {
        "multivalued": true,
        "pageProviderName": "myCustomProvider",
        "placeholder": "Add documents...",
        "required": true,
        "suggestionPlaceholder": "Add one or more documents",
        "type": "suggest"
    }
}
```
