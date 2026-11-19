---
"ft:title": "HOWTO: Use Web UI Internal Events"
"ft:originId": "nuxeo_nxdoc_2023_how-to-use-events_index"
---
<!-- source: nxdoc\2023\how-to-use-events\index.html -->

You can fire a couple of events from your extensions/contributions in order to tell the Web UI to perform some actions. Here are the common and useful ones:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Event name</th>
<th>Purpose</th>
<th>Context</th>
<th>Event details</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>navigate</code></td>
<td>Navigate to a document</td>
<td>Can be fired from anywhere</td>
<td><code>doc</code>: the document to navigate to</td>
</tr>
<tr>
<td><code>notify</code></td>
<td>Toast a message</td>
<td>Can be fired from anywhere</td>
<td><code>message</code>: the message to be toasted</td>
</tr>
<tr>
<td><code>document-updated</code></td>
<td>Refresh the current document</td>
<td>Can be fired from anywhere</td>
<td></td>
</tr>
<tr>
<td><code>refresh</code></td>
<td>Update the current listing by fetching data from the server. Does not keep selection.</td>
<td>Can be fired in result listings</td>
<td></td>
</tr>
<tr>
<td><code>refresh-display</code></td>
<td>Refresh the display of the current listing to adapt to the screen size. Does not update the information on screen. Keeps current selection.</td>
<td>Can be fired in result listings</td>
<td></td>
</tr>
</tbody>
</table>

As a reminder, you can fire your custom events

- with Polymer 2 legacy syntax:

        this.fire('navigate', {
         doc: this.document
        });

- with Polymer 2 ES6 class-based syntax:

        const event = new CustomEvent('navigate', {
         composed: true,
         bubbles: true,
         detail: {
             doc: this.document
         }
        });
        this.dispatchEvent(event);
