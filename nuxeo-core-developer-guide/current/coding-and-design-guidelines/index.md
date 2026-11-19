---
"ft:title": "Coding and Design Guidelines"
"ft:originId": "nuxeo_corg_coding-and-design-guidelines_index"
---
<!-- source: corg\coding-and-design-guidelines\index.html -->

Beside all the QA and CI tools providing code analysis and safety nets, the Nuxeo strategy about code quality relies on **continuous improvement**. It is not viable, nor wanted (for stability purpose), to update the whole code once or regularly regarding a specific subject. When editing a class, one must improve its quality in the mean time:

- first, update the header and format the code,
- then, clean up the code (dead parts, unused imports, potential NPE, field overwrite, deprecated usage, synchronize POM...),
- finally, do the work for which you opened that class.

Keep in mind that quality development rule: **don't increase the debt, reduce the debt**.

This chapter lists some rules that must be strictly followed when contributing to Nuxeo source code.

- [Copyright and license headers](https://docs.hyland.com/access?ft:originId=nuxeo_corg_copyright-and-license-headers_index)
- [Maven Coding Rules](https://docs.hyland.com/access?ft:originId=nuxeo_corg_maven-coding-rules_index)
- [Java Code Style](https://docs.hyland.com/access?ft:originId=nuxeo_corg_java-code-style_index)
- [Catching Exceptions](https://docs.hyland.com/access?ft:originId=nuxeo_corg_catching-exceptions_index)
- [Secure Coding](https://docs.hyland.com/access?ft:originId=nuxeo_corg_secure-coding_index)

    - [Cross Site Scripting](https://docs.hyland.com/access?ft:originId=nuxeo_corg_cross-site-scripting_index)

- [GWT compilation tuning](https://docs.hyland.com/access?ft:originId=nuxeo_corg_gwt-compilation-tuning_index)
- [Rules for Distributions](https://docs.hyland.com/access?ft:originId=nuxeo_corg_rules-for-distributions_index)
- [JavaScript code style](https://docs.hyland.com/access?ft:originId=nuxeo_corg_javascript-code-style_index)
- [XML or XML-like files code style](https://docs.hyland.com/access?ft:originId=nuxeo_corg_xml-or-xml-like-files-code-style_index)
- [Writing tests working with dates](https://docs.hyland.com/access?ft:originId=nuxeo_corg_writing-tests-working-with-dates_index)
- [What is Needed to Design a REST API](https://docs.hyland.com/access?ft:originId=nuxeo_corg_what-is-needed-to-design-a-rest-api_index)
- [README Template](https://docs.hyland.com/access?ft:originId=nuxeo_corg_readme-template_index)
- [User Interface Guidelines](https://docs.hyland.com/access?ft:originId=nuxeo_corg_user-interface-guidelines_index)
- Field, Variable and Parameter Value Enforcement
- [Temporary Files](https://docs.hyland.com/access?ft:originId=nuxeo_corg_temporary-files_index)
- [Data and Configuration Changes between Nuxeo Versions](https://docs.hyland.com/access?ft:originId=nuxeo_corg_data-and-configuration-changes-between-nuxeo-versions_index)
