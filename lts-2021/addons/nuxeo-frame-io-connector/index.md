---
"ft:title": "Nuxeo Frame.Io Connector"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2021"
"ft:locale": "en-US"
"ArchiveStatus": "Archived"
"ft:originId": "nuxeo_nxdoc_2021_nuxeo-frameio_index"
---
<!-- source: nxdoc\2021\nuxeo-frameio\index.html -->

The Nuxeo Frame.io connector allows users to improve their capabilities of syncing and collaborating on content from/to Adobe Premiere, and other video editing tools, through Frame.io.

It enables you to store master files in Nuxeo, but collaborate on lower resolution proxies through Frame.io. You can therefore do all the review work in Frame.io and once you are finished, send your finished video back to Nuxeo. It will import the Master file along with its Frame.io metadata, comments and annotations.

This page will help you to:

- Configure the Frame.io account.
- Deploy and configure the Frame.io add-on for Nuxeo.
- Test the add-on.

## Installation

### Frame.io Setup

#### Registration

1. You first need to register a [Frame IO account or connect to your account](https://www.frame.io).
2. Create a team/verify that all users within your team have the correct access permissions.
3. Create a new project and upload some assets.

<img src="images/6f0d7adb-cd5e-48c9-a8fd-4443e09f1ba5.png" alt="frameio-create-project.png" width="650">

#### Create an OAuth 2 Application

A user with administrator priveleges on the Frame.io account needs to create the Oauth 2 application. <br> For this you can:

1. Click on your at the top left, and click on **Apps & Integration**.

    <img src="images/a5c66480-9be6-4563-a100-aabeae1a1ce9.png" alt="frameio-apps-and-integrations.png" width="650">

2. From the left menu, select the **Apps** link in the **Developer** category.

    ![frameio-apps-developer.png](images/d601cc95-ff6d-4ee4-b8d7-12d19683fcba.png)


**In case of blank page:**

1. Login to the Frame.io developer site at [https://developer.frame.io](https://developer.frame.io)
2. Navigate to [https://developer.frame.io/app/oauth-apps](https://developer.frame.io/app/oauth-apps)

    <img src="images/7df055c8-5051-4ffe-8c70-9774086b368f.png" alt="frameio-developer.png" width="650">

    <img src="images/60ee2451-ce78-4fd7-a605-eab4b435f42d.png" alt="frameio-create-oauth-app.png" width="350">

3. Click the **Create an OAuth app** button.
4. Fill in the form:

    - **Name:** Nuxeo
    - **Redirect URL:** your instance: [https://nightly.nuxeo.com/nuxeo/site/oauth2/frameio/callback](https://nightly.nuxeo.com/nuxeo/site/oauth2/frameio/callback)
    - **Uses PKCE:** false
    - **Scopes:** `action.create,action.delete,account.read,comment.read,action.update,action.read,team.read,asset.read,asset.create,asset.update,project.read,offline`

        <img src="images/8082e52a-7730-415c-9767-4ebdeb81297f.png" alt="frameio-edit-oauth-app.png" width="350">


It should look like this in the end:

<img src="images/01843d62-630e-477d-b385-2b16179b3a6d.png" alt="frameio-oauth-app-endresult.png" width="350">

!!! Caution
    You'll want save the Client Id and Client Secret because we will need them at a later stage.


### Nuxeo Side

#### Prerequisites

Your Nuxeo instance must be live.<br> As an example: [https://nightly.nuxeo.com/nuxeo](https://nightly.nuxeo.com/nuxeo)

The URL should match the previously created OAuth 2 app redirect URL on the Frame IO side!

#### Addon Deployment

1. Stop your nuxeo instance:

        /opt/nuxeo/bin/nuxeoctl stop

2. Install the Frame.io <> Nuxeo add-on as you would any other:

        /opt/nuxeo/bin/nuxeoctl mp-install nuxeo-frameio

3. Start your Nuxeo instance:

        /opt/nuxeo/bin/nuxeoctl start


#### Register the Frame.io provider

Only an administrator user is able to register the Frame.io provider. You only need to do this once to enable folder-binding functionality for your team.

1. Log into the Nuxeo UI with Administrative privileges.
2. From the left menu, go to **Administration**, then **Cloud Services**.

    <img src="images/e82a1a6a-13f5-4712-9e89-8a2f096d8ded.png" alt="frameio-cloud-services.png" width="650">

3. Add a new provider.

The following form will be pre-filled for you, you only need to add the Client ID and Client Secret, enable the provider and enable the service.

Fill the form:

- **Service name**: frameio
- **Description**: Frame.io Provider
- **Client ID**: paste from Frame.io Oauth 2 application
- **Client Secret**: paste from Frame.io Oauth 2 application
- **Authorization Server URL**: [https://applications.frame.io/oauth2/auth](https://applications.frame.io/oauth2/auth)
- **Token Server URL**: [https://applications.frame.io/oauth2/token](https://applications.frame.io/oauth2/token)
- **User Authorization URL**:
- **Scopes**: `action.create,action.delete,account.read,comment.read,action.update,action.read,team.read,asset.read,asset.create,asset.update,project.read`

    <img src="images/cb9cf58b-8e04-4e49-9cc2-cb80acb0b833.png" alt="frameio-edit-provider-entry.png" width="450">


Your team will now be ready to bind folders with their Frame.io projects.

## Use Case

### Prerequisites

The user must have:

- A Frame.io account
- Access priveles to the Frame.io project
- A Nuxeo account

### Step 1: Bind a Nuxeo folder with a Frame.io project.

1. Login to Nuxeo.
2. Create a new Folder or go to an existing one.
3. From the summary view, click the **Bind to Frame.io** option, available on the action menu.

    <img src="images/0e55f3a5-38c9-4623-92fc-446c4853ce24.png" alt="frameio-bind-to-frameio.png" width="650">

4. A pop-up is displayed.<br> You can name the Custom Action that will appear on the Frame.io side to push assets to your Nuxeo repository. You can call it **Publish to Nuxeo** for example.

    !!! Caution
        If you want to bind another folder, another Custom Action will be created and you will need to name it differently.


5. Fill the form and click the **Validate** button.

    <img src="images/e993a397-45e3-40f1-b638-babf49729f06.png" alt="frameio-popup-bind-folder.png" width="350">

6. Take a look at the new tab named **Frame IO**.<br> You can now see that your folder is bound with the Frame.io team we selected earlier.

    <img src="images/9d97b65d-fd4e-4827-9d53-211e915692d4.png" alt="frameio-tab-webui.png" width="650">


### Step 2: Push an asset from Frame.io to Nuxeo

1. Login to Frame.io.
2. Navigate to the shared project.
3. Select a file and push the file to Nuxeo using the custom action.

    <img src="images/b5a369af-151f-4ef3-a2ec-0da5231ca753.png" alt="frameio-publish-to-nuxeo.png" width="650">

4. After a few seconds, the popup displays "Asset pushed to Nuxeo”.<br> It means that the video is being sent to Nuxeo and is currently being uploaded into your Nuxeo folder. You will receive an email notification when your video is available in your Nuxeo folder.

    <img src="images/a37a3023-b68c-46c6-b239-d394b9d9207b.png" alt="frameio-popup-success.png" width="350">


### Step 3: Check the new created document into Nuxeo

From the summary view of the bound folder, check the new created document.

<img src="images/1862837c-a505-44fd-b7fc-100dbe1eaac4.png" alt="frameio-summary-view-bound-folder.png" width="650">

You are now able to retrieve your video and read the metadata imported from Frame.io in the Frame.io document tab.

Note that, if you are sending a new version of the video from Frame.io, we will then increment the version in Nuxeo following your rules.

<img src="images/c87fb71e-aedb-400f-8fa5-496f9d7d9715.png" alt="frameio-tab-new-version.png" width="650">

### Optional: UnBind a Nuxeo Folder with a Frame.io project.

<img src="images/5f5bfc7a-f94d-45e5-ae22-7864bd40b4b0.png" alt="frameio-unbind-nuxeo-folder.png" width="650">

At any given moment, you are able to unbid your folder with your Frame.io project.<br> This will have immediate effect and your Frame.io team members won’t be able to send new content to your Nuxeo folder.

!!! Note
    Everything that was previously pushed to your Nuxeo folder will stay in your folder.


## Version 1.3 Use Case: Push Assets from Nuxeo to Frame.io

You will now be able to send assets stored in Nuxeo to Frame.io to start your approval workflow on the selected assets. The Bind flow remains the same as before and is defined in the V1 addon explained earlier.

Into the Nuxeo folder, each compatible asset has now the “Push to Frame.io” action. You can send a single document or send them in bulk.

<img src="images/ca1f2554-ca3d-457d-a4c2-5307203e86b9.png" alt="frameio-single-push-action" width="650">

<img src="images/46ae891e-dba3-4aa6-805a-0938881ece57.png" alt="frameio-bulk-push-action" width="650">

If the folder is not bound: action fire an error bubble message that display “Folder not bound"

When action is selected, a popup is displayed to:

- Choose the team if the folder is bound to several teams
- Choose the project
- Choose the destination folder in Frame.io

<img src="images/41b2caee-5b8e-43be-a257-f8fb9bb905da.png" alt="frameio-target-folder-popup" width="650">

<img src="images/70776839-f49b-4547-af4c-9107aac9c177.png" alt="frame.io-push-popup" width="650">

You will also see a success popup message letting you know the document is being sent to frame.io.

<img src="images/d4660e9c-1059-431e-b832-c699f723c0cb.png" alt="frameio-push-success-message" width="650">

The Nuxeo document is now locked.

<img src="images/cd6801df-c710-4bc8-a0a3-2a3460cb222f.png" alt="frameio-lock" width="650">

The binary file is asynchronously uploaded in Frame.io, then The Frame.io facet is attached to the document to store the asset ID. Once the asset arrives to Frame.io, the user making the action will receive an email confirmation when the document is uploaded.

<img src="images/7f89640e-4abd-4585-97a9-0cb939b8adc6.png" alt="Frame.io-pushed-asset" width="650">

The document remains locked until the assets is approved on the Frame.io side and sent back to Nuxeo. Once you push back the asset to Nuxeo, then a new version is created and the document is unlocked.

<img src="images/233538c5-d662-431b-9519-dbe053e8b3f5.png" alt="frameio-version" width="650">

## Version 1.4 Use Case: Synchronize Frame.io Folders in Nuxeo

<img src="images/27075823-0d4d-46d9-a364-3b58a369bcdd.png" alt="Sync folders" width="650">

Flow: For each Nuxeo folder that is not synchronized or linked to Frame.io, an option called "Sync to Frame.io folder" is available. Multi-folder level support is included.

The authentication state is checked, and if not authenticated, the OAuth flow is initiated.

A synchronization popup appears, allowing the user to select the following: the Frame.io team, the Frame.io project, the Frame.io project subfolder (using a browsing widget that displays the Frame.io folder tree), and the document type to be used on the Nuxeo side for storing assets.

Upon submission, a "Frame.io sync" tab is added to the Nuxeo folder.

Asynchronous synchronization begins, creating a document per asset in the Nuxeo selected folder.

When the user clicks on the "refresh sync" button, the authentication state is checked, and if not authenticated, the OAuth flow is initiated.

Synchronization starts using the parameters displayed in the tab.

When the user clicks on the "remove sync" button, it becomes impossible to resync until a new synchronization is configured from the folder action.
