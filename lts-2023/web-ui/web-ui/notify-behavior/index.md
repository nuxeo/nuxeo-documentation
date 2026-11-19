---
"ft:title": "Notify Behavior"
"ft:originId": "nuxeo_nxdoc_2023_notify-behavior_index"
---
<!-- source: nxdoc\2023\notify-behavior\index.html -->

In [ELEMENTS-326](https://hyland-sync.atlassian.net/browse/ELEMENTS-326) we introduced the `nuxeo-notify-behavior`, as an effort to standardize the way our custom elements send notifications upwards in the DOM.

Before the introduction of this behavior, elements would fire a `notify` event via `dispatchEvent` to report information to parent elements. However, this strategy was faulty when the element was not connected to the DOM (e.g., if it was hidden either by a dom-if or a nuxeo-filter).

To address this problem, the new behavior exposes a `notify` method that fires a `notify` event from:

- the current element, if it is attached to the DOM.
- a fallback target element if the current element is disconnected.

The fallback element can be set with a helper method and it can be used at the application level.

On Nuxeo Web UI, the fallback element is the `nuxeo-app` (see [WEBUI-1060](https://hyland-sync.atlassian.net/browse/WEBUI-1060)).

## How to Use the Behavior

To use the `nuxeo-notify-behavior` in your custom elements, import the behavior with:

```
import { NotifyBehavior } from '@nuxeo/nuxeo-elements/nuxeo-notify-behavior.js';
```

Next, you just need to call the `notify` method with the required event `options` object (depends on the element handling the event):

```
_customElementMethod() {
  this.notify({ message: 'A custom message.' });
}
```

Nuxeo Web UI exposes a set of default options to control the notifications, namely:

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Option</th>
<th>Description</th>
<th>Default value</th>
</tr>
</thead>
<tbody>
<tr>
<td>abort</td>
<td>Displays a button to control if a running action can be aborted or not <br>(since version 3.0.6 - see <a href="https://hyland-sync.atlassian.net/browse/WEBUI-1102">WEBUI-1102</a>).</td>
<td>false</td>
</tr>
<tr>
<td>close</td>
<td>Indicates if the notification should be closed before any other action.</td>
<td>false</td>
</tr>
<tr>
<td>dismissible</td>
<td>Displays a button to allow the user to dismiss the notification.</td>
<td>false</td>
</tr>
<tr>
<td>duration</td>
<td>Automatic notification dismiss timeout in milliseconds. <br>Use 0 for a sticky notification that can be closed by sending another notify request with the <code>close</code> option set to <code>true</code>.</td>
<td>4000</td>
</tr>
<tr>
<td>message</td>
<td>A string containing the message to be displayed in the notification.</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

## Set the Fallback Notification Target

To set the fallback notification target, please import the method using:

```
import { setFallbackNotificationTarget } from '@nuxeo/nuxeo-elements/nuxeo-notify-behavior.js';
```

And call `setFallbackNotificationTarget`, passing the target:

```
setFallbackNotificationTarget(myCustomFallbackNotificationTargetElement);
```
