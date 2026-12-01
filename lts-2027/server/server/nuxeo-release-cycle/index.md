---
"ft:title": "Nuxeo Release Cycle"
"ft:originId": "nuxeo_nxdoc_nuxeo-release-cycle_index"
---
<!-- source: nxdoc\nuxeo-release-cycle\index.html -->

The Nuxeo release cycle is centered around **two release types**:

- **LTS releases every 18 to 24 months**. LTS releases can be seen as major releases. They can introduce non-transparent architecture, data, or code migration steps.
- **LTS updates every three weeks during the active phase** of the LTS (More on “Active” status below) and monthly when in the maintenance phase. LTS updates do not require any architecture, data, or code migration steps, making them easy and secure to install regularly.

!!! Tip
    As always, critical security fix updates are scheduled for release as soon as they are ready.


Nuxeo defines three distinct phases of the LTS lifecycle:

- **Active**: The LTS updates deliver both bug fixes and new features and improvements. The active window lasts at least a year and until the next LTS version is released. When we deliver an LTS Update that includes new features that affect user interfaces, we will flag these changes and disable them by default. Examples include a new user action, a new menu entry, a new document tree, etc. Application builders can review the list of new features available along the LTS lifecycle and enable them individually. Flagged features will become the default option in the next active LTS release.
- **Maintenance**: The LTS updates deliver bug fixes only. The maintenance phase for a given LTS lasts two years after its active phase. LTS releases are available for at least three years. For instance, if the active period lasts two years, then the entire LTS cycle will last four years.
- **End of Life** (end of maintenance end): once the maintenance phase ends, the LTS version will no longer receive updates.

LTS versions take the number of the year during which they are released. For example, our latest LTS release, which was launched this year, is LTS 2023. LTS releases are driven by the release’s scope, which explains the variation of the period between two LTS releases.

The major releases trend provides our customers more time to migrate while still benefiting from the most recent product evolutions.

**Supported Versions:**

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Version</th>
<th>Release Date</th>
<th>Active Date</th>
<th>Maintenance Date</th>
<th>Maintenance End</th>
</tr>
</thead>
<tbody>
<tr>
<td>LTS 2025</td>
<td>03/31/2025</td>
<td>03/31/2025</td>
<td>04/02/2027</td>
<td>04/28/2028</td>
</tr>
<tr>
<td>LTS 2023</td>
<td>07/18/2023</td>
<td>07/18/2023</td>
<td>07/18/2025</td>
<td>07/18/2027</td>
</tr>
<tr>
<td>LTS 2021</td>
<td>01/21/2021</td>
<td>01/21/2021</td>
<td>07/18/2023</td>
<td>04/07/2025</td>
</tr>
</tbody>
</table>
