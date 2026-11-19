---
"ft:title": "Extending The Shell"
"ft:originId": "nuxeo_nxdoc_2023_extending-the-shell_index"
---
<!-- source: nxdoc\2023\extending-the-shell\index.html -->

This section is intended for developers who wants to provide new Shell commands, namespaces or Shell Features.

**Table of contents:**

- [Shell Features](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_shell-features_index) — In order to install new commands to existing namespaces or to register new namespaces, completors, injector providers or other Shell objects you must create a new Shell Feature.
- [Shell Commands](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_shell-commands_index) — Let's look now into Command implementation details.
- [Shell Namespaces](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_shell-namespaces_index) — We've already seen how to add new Shell Features and how to implement new commands. This last chapter is talking a bit about Shell Namespaces.
- [Shell Documentation](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_shell-documentation_index) — Commands are self documented by using annotations. These annotations are used to generate the base of the command documentation, like: short description, syntax, options, arguments etc. Using this information the shell automatically generates basic help for you.
