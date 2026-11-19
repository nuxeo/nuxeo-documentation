---
"ft:title": "Nuxeo Zapier Integration"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2023"
"ft:locale": "en-US"
"ft:originId": "nuxeo_nxdoc_2023_nuxeo-zapier_index"
---
<!-- source: nxdoc\2023\nuxeo-zapier\index.html -->

The [Nuxeo Zapier Integration](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-zapier) addon is a plugin containing all the components to integrate Nuxeo Platform with the Zapier Platform.

[Zapier](https://zapier.com) provides workflows to automate the usage of web applications together. It is often described as a translator between Web APIs.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-zapier/dashboard.png" alt="image" width="450"> -->

The Nuxeo Zapier integration allows end-user to:

- Authenticate against Nuxeo instances with the addon setup via OAuth 2
- Configure Nuxeo Platform to subscribe to all Nuxeo Notifications (by default and custom)
- Commands Nuxeo Platform via Nuxeo Automation operations

## Prerequisites

- Make sure to [register to Nuxeo Online Services](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_registering-your-nuxeo-instance_index) using the `nuxeoctl register` command line.
- The `nuxeo-jsf-ui` addon installed on your instance.

## Installation

### From Command Line

**Linux/Mac**:

```
    NUXEO_HOME/bin/nuxeoctl mp-install nuxeo-zapier
```

**Windows**:

```
    NUXEO_HOME\bin\nuxeoctl.bat mp-install nuxeo-zapier
```

### From the Marketplace

Install [the Nuxeo Zapier Integration Package](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-zapier).

## Configuration

### Nuxeo Setup

1. Start your server, log in as Administrator/Administrator
2. Go to JSF UI using the url `{server:port}/nuxeo/jsf` and go to **ADMIN** > **Cloud Services** > **Consumers**
3. Click on the **Add** button at the top right and fill in the popup window to configure **nuxeo-zapier**

    - **Name**: as you want
    - **Client ID**: `nuxeo-zapier`
    - **Client Secret**: Add your custom value (to be reused on Zapier's side)
    - **Redirect URIs**: Enter the URL provided by Zapier when configuring you *Zap* (see [Zapier documentation](https://platform.zapier.com/docs/oauth)).

        - Typically: `https://zapier.com/dashboard/auth/oauth/return/App<YOUR_APP_ID>CLIAPI/`

    - Check the **Auto-grant** box
    - Check the **Activated** box


## Usage

You have two general ways to use Zapier with Nuxeo:

**By creating triggers**:

This will let Zapier subscribe to Nuxeo notifications (default or custom) for receiving Nuxeo events to forward to different other applications (Gmail, Trello, Youtube, Facebook, Dropbox, Slack, Salesforce, etc.)

**By creating actions**:

This will let you post data and/or execute processes on Nuxeo Platform after a trigger from another app (Gmail, Trello, Youtube, Facebook, Dropbox, Slack, Salesforce...) has been executed.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-zapier/steps.png" alt="image" width="250"> -->

### Authentication

When creating a Nuxeo trigger or action on Zapier, you will need to authenticate via OAuth 2.

On this screen, set the URL of your Nuxeo instance with the secret you set (as mentioned above in the Nuxeo Setup section). You will be invited to type your credentials for authenticating Zapier against Nuxeo.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-zapier/auth.png" alt="image" width="450"> -->

### Triggers

Two Nuxeo triggers are available on the Zapier platform:

- A generic trigger that allows you to select the notification you would like to subscribe to.
- A trigger that notifies Zapier each time a document is created for a given type(s).

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-zapier/triggers.png" alt="image" width="450"> -->

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-zapier/genericnotif.png" alt="image" width="450"> -->

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-zapier/specificnotif.png" alt="image" width="450"> -->

### Specific Actions

Five Nuxeo specific Actions are available on the Zapier platform:

- Attach binary on a given document
- Create a document in a given location
- Update a given document
- Import a document in a given location
- Start a workflow on the given document(s)

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-zapier/actions.png" alt="image" width="450"> -->

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-zapier/wf.png" alt="image" width="450"> -->

### Generic Automation Action

There is also one generic action to use any Nuxeo Automation operations:

- You select any operations provided by the platform (default or custom)
- Be careful to set inputs if required (Zapier won't validate this form)
- Don't forget to set at least the required parameters

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/nuxeo-zapier/genericoperation.png" alt="image" width="450"> -->

Regarding the metadata properties if suggested by the form, you can use the following format:

```
dc:title=######
dc:description=######
....
```

Jump lines to set another metadata (and don't forget you can use the dropdown to use the Zapier metadata results in this template).

[**For more information, check the README** &#8594;](https://raw.githubusercontent.com/nuxeo-sandbox/nuxeo-zapier/master/README.md)
