---
"ft:title": "Nuxeo Vision"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2019"
"ft:locale": "en-US"
"ArchiveStatus": "Archived"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-vision_index"
---
<!-- source: nxdoc\1010\nuxeo-vision\index.html -->

The [Nuxeo Vision](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-vision) addon provides a gateway to computer vision services. Currently it supports the Google Vision API and Amazon Rekognition API. Other services can be easily integrated as they become available. These external services allow you to understand the content of an image by encapsulating powerful machine learning models. This gateway provides a wide range of features including shape recognition, auto-classification of images, OCR, face detection and more.

!!! Tip
    **Hyland University:**

    Watch the related courses on Hyland University

    - [DAM with Nuxeo Vision](https://university.hyland.com/courses/e4034)
    - [Expert Session - Going further with Nuxeo Vision](https://university.hyland.com/courses/e4128)

        <img src="images/university-nuxeo-vision.png" alt="image" width="450">



## Installation and Configuration

This addon requires no specific installation steps. It can be installed like any other package with [nuxeoctl command line](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installing-a-new-package-on-your-instance_index) or [from the Update Center](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installing-a-new-package-on-your-instance_index).

To install the Nuxeo Vision Package, you have several options:

- From the Nuxeo Marketplace: install [the Nuxeo Vision package](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-vision).
- From the command line: `nuxeoctl mp-install nuxeo-vision`.
- From the Admin Center on JSF UI, go to **Admin** > **Update Center** > **Packages from Nuxeo Marketplace**.

### Google Vision Configuration

- Configure a [Google service account](https://developers.google.com/identity/protocols/OAuth2ServiceAccount)
- Google Cloud Computing invoicing changes from time to time: it is likely that you'll need to activate billing on your account.
- You can generate either an API Key or a Service Account Key (saved as a JSON file)

!!! Caution
    It is a common Security best practice to use an API key, we recommend avoiding using a service account.


- If you generated an API key, use the `org.nuxeo.vision.google.key` parameter:

        org.nuxeo.vision.google.key=[your_api_key_goes_here]

- If you created a Service Account Key, install it on your server and edit your `nuxeo.conf` to add the full path to the file:

        org.nuxeo.vision.google.credential=[path_to_credentials_goes_here]


See [Google Documentation about Vision](https://cloud.google.com/vision/) for more information.

### AWS Rekognition Configuration

- Configure a key/secret pair in the [AWS console](http://docs.aws.amazon.com/general/latest/gr/managing-aws-access-keys.html)
- Check the [FAQ](https://aws.amazon.com/rekognition/faqs/) to see in which regions the API is available
- Edit `nuxeo.conf` with the suitable information:

        org.nuxeo.vision.default.provider=aws
        nuxeo.aws.region=
        nuxeo.aws.accessKeyId=
        nuxeo.aws.secretKey=


## Functional Overview

By default, the Computer Vision Service is called every time the main binary file of a picture or video document is updated. Classification labels are stored in the Tags property.

<img src="images/Google-Cloud-Vision-Screenshot-Church.png" alt="image" width="500">

For videos, the platform sends the images of the storyboard to the cloud service.

<img src="images/Google-Cloud-Vision-Video-WebUI.png" alt="image" width="500">

## Customization

### Overriding the Default Behavior

The default behavior is defined in two automation chains which can be overridden with an XML contribution.

1. Once the addon is installed on your Nuxeo instance, import the `VisionOp` operation definition in your Studio project. See the instructions on the page [Referencing an Externally Defined Operation](https://docs.hyland.com/access?ft:originId=nuxeo_studio_referencing-an-externally-defined-operation_index).
2. Create your automation chains and use the operation inside them. You can use the [regular automation chains](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-create-an-automation-chain_index) or [Automation Scripting](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_automation-scripting_index).
3. [Create an XML extension](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_how-to-contribute-to-an-extension_index) that specifies that your automation chains should be used.

        <extension target="org.nuxeo.vision.core.service" point="configuration">
            <configuration>
                <defaultProviderName>${org.nuxeo.vision.default.provider:=}</defaultProviderName>
                <pictureMapperChainName>MY_PICTURE_CHAIN</pictureMapperChainName>
                <videoMapperChainName>MY_VIDEO_CHAIN</videoMapperChainName>
            </configuration>
        </extension>

4. [Deploy](https://docs.hyland.com/access?ft:originId=nuxeo_studio_deploying-your-project-in-dev-mode_index) your Studio customization.

### Disabling the Default Behavior

The default behavior can also be completely disabled with the following contribution:

```
<extension target="org.nuxeo.ecm.core.event.EventServiceComponent" point="listener">
    <listener name="visionPictureConversionChangedListener" class="org.nuxeo.vision.core.listener.PictureConversionChangedListener" enabled="false"></listener>
    <listener name="visionVideoChangedListener" class="org.nuxeo.vision.core.listener.VideoStoryboardChangedListener" enabled="false"></listener>
</extension>
```

## Core Implementation

### VisionOp Operation

In order to enable you to build your own custom logic, the addon provides an automation operation, called `VisionOp`. This operation takes a blob or list of blobs as input and calls the Computer Vision service for each one.

The result of the operation is stored in a context variable and is an object of type [VisionResponse](https://github.com/nuxeo/nuxeo-vision/blob/master/nuxeo-vision-core/src/main/java/org/nuxeo/vision/core/service/VisionResponse.java).

Here is how the operation is used in the default chain:

```
function run(input, params) {
    var blob = Picture.GetView(input, {
        'viewName': 'Medium'
    });
    blob = VisionOp(blob, {
        features: ['LABEL_DETECTION'],
        maxResults: 5,
        outputVariable: 'annotations'
    });

    var annotations = ctx.annotations;
    if (annotations === undefined || annotations.length === 0) {
        return;
    }
    var textAndLabels = annotations[0];
    // build tag list
    var labels = textAndLabels.getClassificationLabels();
    if (labels !== undefined && labels !== null && labels.length > 0) {
        var tags = [];
        for (var i = 0; i < labels.length; i++) {
            var label = labels[i];
            var tag = label.getText();
            if (tag ===undefined || tag ===null) {
                continue;
            }
            tags.push(tag.replace(/[^A-Z0-9]+/ig,'+'));
        }
        input = Services.TagDocument(input, {'tags': tags});
    }
    input = Document.Save(input, {});
    return input;
}
```

### Listeners and Events

When using the *default* implementation, Nuxeo Vision sends events once the processing is done:

- After handing a picture, it sends the `visionOnImageDone` event
- After processing a video (actually, the video storyboard), it sends the `visionOnVideoDone` event

Listening to these events is a good way to process your own business logic when it depends on the result of the tagging: you are then sure it was processed with no error. If an error occurred during the call to the service, these events are not fired and `server.log` will contain the error stack.

These events are not sent if automatic processing had been disabled, and they are not sent by the `VisionOp` operation. If you change the behavior, you may want to send the events (this depends on your configuration)

## Google Vision and AWS Rekognition API Limitations

- Google Vision API has some known and documented [limitations](https://cloud.google.com/vision/docs/supported-files) you should be aware of.
- You should also regularly check [Google Vision API documentation](https://cloud.google.com/vision/docs/) for changes. For example, at the time the API was first released, TIFF was not supported. It supports it as of December 2018, etc.
- Amazon Rekognition doesn't provide text-recognition services (OCR). Nuxeo Vision implements only *labels detection* and *safe search*.

Also, as these are cloud services, these limitations evolve, change, maybe depending on a subscription, etc.
