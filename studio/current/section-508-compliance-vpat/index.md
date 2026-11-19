---
"ft:title": "Section 508 Compliance (VPAT)"
"ft:originId": "nuxeo_studio_section-508-compliance-vpat_index"
---
<!-- source: studio\section-508-compliance-vpat\index.html -->

**Date**: April 30, 2014

**Product**: Nuxeo Studio

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th colspan="3">Summary Table</th>
</tr>
</thead>
<tbody>
<tr>
<td>Guideline</td>
<td>Applicable</td>
<td>Compliance</td>
</tr>
<tr>
<td>Section 1194.21 Software Applications and Operating Systems</td>
<td>Applicable</td>
<td>Supports with exceptions</td>
</tr>
<tr>
<td>Section 1194.22 Web-based internet information and applications</td>
<td>Applicable</td>
<td>Supports with exceptions</td>
</tr>
<tr>
<td>Section 1194.23 Telecommunications Products</td>
<td>Not Applicable</td>
<td>-</td>
</tr>
<tr>
<td>Section 1194.24 Video and Multi-media Products</td>
<td>Not Applicable</td>
<td>-</td>
</tr>
<tr>
<td>Section 1194.25 Self-Contained, Closed Products</td>
<td>Not Applicable</td>
<td>-</td>
</tr>
<tr>
<td>Section 1194.26 Desktop and Portable Computers</td>
<td>Not Applicable</td>
<td>-</td>
</tr>
<tr>
<td>Section 1194.31 Functional Performance Criteria</td>
<td>Applicable</td>
<td>Supports with exceptions</td>
</tr>
<tr>
<td>Section 1194.41 Information, Documentation, and Support</td>
<td>Applicable</td>
<td>Supports with exceptions</td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td colspan="3">Section 1194.21 Software Applications and Operating Systems</td>
</tr>
<tr>
<td>Criteria</td>
<td>Supporting Features</td>
<td>Remarks</td>
</tr>
<tr>
<td>(a) When software is designed to run on a system that has a keyboard, product functions shall be executable from a keyboard where the function itself or the result of performing a function can be discerned textually.</td>
<td>Supports with exceptions</td>
<td>Most of Nuxeo Studio&#x27;s core functionality is keyboard accessible. Exceptions are: Setting hidden tabs (Document Type), &quot;New&quot; button</td>
</tr>
<tr>
<td>(b) Applications shall not disrupt or disable activated features of other products that are identified as accessibility features, where those features are developed and documented according to industry standards. Applications also shall not disrupt or disable activated features of any operating system that are identified as accessibility features where the application programming interface for those accessibility features has been documented by the manufacturer of the operating system and is available to the product developer.</td>
<td>Supports</td>
<td>Nuxeo Studio does not interfere with or deactivate the accessibility features of the operating system.</td>
</tr>
<tr>
<td>(c) A well-defined on-screen indication of the current focus shall be provided that movesamong interactive interface elements as the input focus changes. The focus shall be programmatically exposed so that Assistive Technology can track focus and focus changes.</td>
<td>Supports with exceptions</td>
<td>Nuxeo Studio provides a visual indication of focus for most interactive elements.</td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>(e) When bitmap images are used to identify controls, status indicators, or other programmatic elements, the meaning assigned to those images shall be consistent throughout an application&#x27;s performance.</td>
<td>Supports</td>
<td>Images are used consistently within Nuxeo Studio.</td>
</tr>
<tr>
<td>(f) Textual information shall be provided through operating system functions for displaying text. The minimum information that shall be made available is text content, text input caret location, and text attributes.</td>
<td>Supports</td>
<td>Textual information is available to assistive technology in Nuxeo Studio.</td>
</tr>
<tr>
<td>(g) Applications shall not override user selected contrast and color selections and other individual display attributes.</td>
<td>Supports with exceptions</td>
<td>Some buttons and other visual information in Nuxeo Studio is either lost or has very low contrast when used in Windows® High Contrast mode.</td>
</tr>
<tr>
<td>(h) When animation is displayed, the information shall be displayable in at least one non-animated presentation mode at the option of the user.</td>
<td>Supports</td>
<td>Nuxeo Studio has no core features that utilize animation.</td>
</tr>
<tr>
<td>(i) Color coding shall not be used as the only means of conveying information, indicating an action, prompting a response, or distinguishing a visual element.</td>
<td>Supports</td>
<td>In some cases Nuxeo Studio uses color to convey information, including: 1. To display items with errors 2. To display items with warnings</td>
</tr>
<tr>
<td>(j) When a product permits a user to adjust color and contrast settings, a variety of color selections capable of producing a range of contrast levels shall be provided.</td>
<td>Not applicable</td>
<td>Nuxeo Studio does not implement such feature</td>
</tr>
<tr>
<td>(k) Software shall not use flashing or blinking text, objects, or other elements having a flash or blink frequency greater than 2 Hz and lower than 55 Hz.</td>
<td>Supports</td>
<td>Nuxeo Studio has no flashing or blinking text, objects or other elements.</td>
</tr>
<tr>
<td>(l) When electronic forms are used, the form shall allow people using Assistive Technology to access the information, field elements, and functionality required for completion and submission of the form, including all directions and cues.</td>
<td>Supports with exceptions</td>
<td>Some form controls do not have accessible names</td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td colspan="3">Section 1194.22 Web-based Internet Information and Applications</td>
</tr>
<tr>
<td>Criteria</td>
<td>Supporting Features</td>
<td>Remarks</td>
</tr>
<tr>
<td>(a) A text equivalent for every non-text element shall be provided (e.g., via &quot;alt&quot;, &quot;longdesc&quot;, or in element content).</td>
<td>Supports with exceptions</td>
<td>Text alternatives are available for core Nuxeo Studio features using non-text elements. Some images do not have alt text, including: Some decorative images used for layout do not include null alt attributes</td>
</tr>
<tr>
<td>(b) Equivalent alternatives for any multimedia presentation shall be synchronized with the presentation.</td>
<td>Supports</td>
<td>Nuxeo Studio core features do not include any multimedia presentations.</td>
</tr>
<tr>
<td>(c) Web pages shall be designed so that all information conveyed with color is also available without color, for example from context or markup.</td>
<td>Supports with exceptions</td>
<td>In some cases Nuxeo Studio uses color to convey information, including: 1. To display items with errors 2. To display items with warnings</td>
</tr>
<tr>
<td>(d) Documents shall be organized so they are readable without requiring an associated style sheet.</td>
<td>Does not support</td>
<td>As Nuxeo Studio is a web-based application (not a document), its UI relies heavily on the use of associated style sheets.</td>
</tr>
<tr>
<td>(e) Redundant text links shall be provided for each active region of a server-side image map.</td>
<td>Not applicable</td>
<td>Nuxeo Studio does not use image maps.</td>
</tr>
<tr>
<td>(f) Client-side image maps shall be provided instead of server-side image maps except where the regions cannot be defined with an available geometric shape.</td>
<td>Not applicable</td>
<td>Nuxeo Studio does not use image maps.</td>
</tr>
<tr>
<td>(g) Row and column headers shall be identified for data tables.</td>
<td>Supports</td>
<td></td>
</tr>
<tr>
<td>(h) Markup shall be used to associate data cells and header cells for data tables that have two or more logical levels of row or column headers.</td>
<td>Not applicable</td>
<td>Nuxeo Studio UI does not contain data tables that have two or more logical levels of row or column headers.</td>
</tr>
<tr>
<td>(i) Frames shall be titled with text that facilitates frame identification and navigation.</td>
<td>Supports</td>
<td>When used for user navigation, frames have title</td>
</tr>
<tr>
<td>(j) Pages shall be designed to avoid causing the screen to flicker with a frequency greater than 2 Hz and lower than 55 Hz.</td>
<td>Supports</td>
<td>Nuxeo Studio UI does not cause screen flicker with a frequency greater than 2 Hz and lower than 55 Hz.</td>
</tr>
<tr>
<td>(k) A text-only page, with equivalent information or functionality, shall be provided to make a web site comply with the provisions of this part, when compliance cannot be accomplished in any other way. The content of the text-only page shall be updated whenever the primary page changes.</td>
<td>Not applicable</td>
<td>Accessibility provisions in Nuxeo Studio can be provided without requiring a separate text-only version.</td>
</tr>
<tr>
<td>(l) When pages utilize scripting languages to display content, or to create interface elements, the information provided by the script shall be identified with functional text that can be read by Assistive Technology.</td>
<td>Supports with exceptions</td>
<td></td>
</tr>
<tr>
<td>(m) When a web page requires that an applet, plug-in or other application be present on the client system to interpret page content, the page must provide a link to a plug-in or applet that complies with §1194.21(a) through (l).</td>
<td>Not applicable</td>
<td>Nuxeo Studio core functionality does not require that an applet, plug-in or other application be present.</td>
</tr>
<tr>
<td>(n) When electronic forms are designed to be completed on-line, the form shall allow people using Assistive Technology to access the information, field elements, and functionality required for completion and submission of the form, including all directions and cues.</td>
<td>Supports with exceptions</td>
<td></td>
</tr>
<tr>
<td>(o) A method shall be provided that permits users to skip repetitive navigation links.</td>
<td>Supports with exceptions</td>
<td></td>
</tr>
<tr>
<td>(p) When a timed response is required, the user shall be alerted and given sufficient time to indicate more time is required.</td>
<td>Supports</td>
<td>Nuxeo Studio does not require a timed response as part of its core functionality.</td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td colspan="3">Section 1194.31 Functional Performance Criteria</td>
</tr>
<tr>
<td>Criteria</td>
<td>Supporting Features</td>
<td>Remarks</td>
</tr>
<tr>
<td>(a) At least one mode of operation and information retrieval that does not require user vision shall be provided, or support for Assistive Technology used by people who are blind or visually impaired shall be provided.</td>
<td>Supports with exceptions</td>
<td>Most of Nuxeo Studio&#x27;s core functionality is keyboard accessible. Setting hidden tabs (Document Type), some buttons</td>
</tr>
<tr>
<td>(b) At least one mode of operation and information retrieval that does not require visual acuity greater than 20/70 shall be provided in audio and enlarged print output working together or independently, or support for Assistive Technology used by people who are visually impaired shall be provided.</td>
<td>Supports</td>
<td>Nuxeo Studio supports the use of screen magnifiers.</td>
</tr>
<tr>
<td>(c) At least one mode of operation and information retrieval that does not require user hearing shall be provided, or support for Assistive Technology used by people who are deaf or hard of hearing shall be provided</td>
<td>Supports</td>
<td>Nuxeo Studio does not require user hearing.</td>
</tr>
<tr>
<td>(d) Where audio information is important for the use of a product, at least one mode of operation and information retrieval shall be provided in an enhanced auditory fashion, or support forassistive hearing devices shall be provided.</td>
<td>Supports</td>
<td>Nuxeo Studio does not require user hearing.</td>
</tr>
<tr>
<td>(e) At least one mode of operation and information retrieval that does not require user speech shall be provided, or support for Assistive Technology used by people with disabilities shall be provided.</td>
<td>Supports</td>
<td>Nuxeo Studio does not require user speech.</td>
</tr>
<tr>
<td>(f) At least one mode of operation and information retrieval that does not require fine motor control or simultaneous actions and that is operable with limited reach and strength shall be provided.</td>
<td>Supports with exceptions</td>
<td></td>
</tr>
<tr>
<td>Most of the parts of Nuxeo Studio that cannot be operated using the keyboard alone have large target areas that would not cause problems for people with fine motor control or limited reach and strength.</td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td colspan="3">Section 1194.41 Information, documentation, and support.</td>
</tr>
<tr>
<td>Criteria</td>
<td>Supporting Features</td>
<td>Remarks</td>
</tr>
<tr>
<td>(a) Product support documentation provided to end-users shall be made available in alternate formats upon request, at no additional charge.</td>
<td>Supports</td>
<td>Online help is available for Nuxeo Studio</td>
</tr>
<tr>
<td>(b) End-users shall have access to a description of the accessibility and compatibility features of products in alternate formats or alternate methods upon request, at no additional charge.</td>
<td>Supports with exceptions</td>
<td>Online help is available for Nuxeo Studio</td>
</tr>
<tr>
<td>(c) Support services for products shall accommodate the communication needs of end-users with disabilities.</td>
<td>Supports with exceptions</td>
<td>Nuxeo Studio Online Documentation is compatible with screen-reader technology. However, only electronic versions of all product support documentation are available.</td>
</tr>
</tbody>
</table>
