---
"ft:title": "Configuration Commands"
"ft:originId": "nuxeo_nxdoc_2023_configuration-commands_index"
---
<!-- source: nxdoc\2023\configuration-commands\index.html -->

!!! Tip
    **Namespace: <em>config</em>:** Commands for configuring the shell.


## background

**NAME** background – Modify the background color used by the shell. This command is available only in UI mode.

**SYNTAX**

```
background
```

## color

**NAME** color – Modify the foreground color used by the shell. This command is available only in UI mode.

**SYNTAX**

```
color
```

## font

**NAME** font – Modify the font used by the shell. This command is available only in UI mode.

**SYNTAX**

```
font
```

## settings

**NAME** settings – Print or modify the shell settings.

**SYNTAX**

```
settings [options] [name] [value]
```

**OPTIONS**

- -reset - [flag] - Reset settings to their defaults. Need to restart shell.

**ARGUMENTS**

- name - [optional] -The variable to print or set.
- value - [optional] -The variable value to set.

## theme

**NAME** theme – Modify the theme used by the shell. This command is available only in UI mode.

**SYNTAX**

```
theme [name]
```

**ARGUMENTS**

- name - [optional] -The theme name to set. If not specified the current theme is printed.
