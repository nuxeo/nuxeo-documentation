---
"ft:title": "Nuxeo Lambda PictureView Conversion"
"prodname": "Nuxeo"
"component": "Addons"
"vrm_release": "LTS 2019"
"ft:locale": "en-US"
"ArchiveStatus": "Archived"
"ft:originId": "nuxeo_nxdoc_1010_nuxeo-lambda-pictureview_index"
---
<!-- source: nxdoc\1010\nuxeo-lambda-pictureview\index.html -->

!!! Tip
    Watch the related courses on Hyland University

    - [DAM Architecture course](https://university.hyland.com/courses/e4033).
    - [LTS 2017 new feature with Nuxeo Stream and the Lambda integration](https://university.hyland.com/courses/e4073) *(min 3'00)*

        <img src="images/nx_lambda_university.png" alt="image" width="600">



## Functional Overview

The [Nuxeo Lambda PictureView Conversion addon](https://connect.nuxeo.com/nuxeo/site/marketplace/package/nuxeo-lambda-marketplace-package) enables users to dramatically improve the Nuxeo picture conversions speed by offloading this heavy processing from Nuxeo/WorkManager to AWS Lambda. As a result, the Nuxeo instance performance are highest when uploading thousands of pictures. Behind the scene, AWS Lambda has access to ImageMagick and generate externally picture conversions from assets stored in S3.

## Prerequisites

- An AWS account with a running Nuxeo instance on Amazon EC2
- The [Amazon S3 Online Storage](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_amazon-s3-online-storage_index) addon configured on your instance
- The [Nuxeo DAM](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_digital-asset-management-dam_index) installed on your instance

## Installation

This addon requires no specific installation steps. It can be installed like any other package with [nuxeoctl command line](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installing-a-new-package-on-your-instance_index) or [from the Update Center](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_installing-a-new-package-on-your-instance_index).

## Configuration

The configuration is made of two steps:

- Creation of the Lambda function
- Configuration of Nuxeo to call the Lambda function

### Lambda Configuration

#### Lambda Function Initialization

- Connect to AWS and search for the **Lambda** service
- Create a new function with the following properties

    - Name: A unique name (`test_nuxeoPictureConversion` for example)
    - Runtime: `Node.js 6.10`
    - Role: You can leave the default value
    - Existing role: `service-role/lambda-role`


Your Lambda function should be initialized:

<img src="images/nx_lambda_initialized.png" alt="image" width="650">

#### Lambda Function Import

- Open your command line editor
- Clone the nuxeo-lambda-pictureview-conversion GitHub project by executing:

        git clone https://github.com/nuxeo/nuxeo-lambda-pictureview-conversion.git

- Go to `nuxeo-lambda-pictureview-conversion/aws_lambda_impl` folder and generate the package using `npm i`
- Go to the `nuxeo_lambda_impl` folder and create a .zip file containing all its content
- In the AWS Lambda function screen, go to the **Function code** section. At this point you need to generate a .zip file which stores the lambda function

    <img src="images/nx_lambda_function_code.png" alt="image" width="450">

- Upload the .zip file in the **Section package** field and update the handler name to `lambda_function.handler`

#### Lambda Function Tuning

- Ensure you have enough memory and your timeout is big enough (in the **Basic settings** section)
- Check also that the timeout duration is reasonable (set to 1 or 3 seconds by default, which doesn't let enough time for picture conversions)

    <img src="images/nx_lambda_memory.png" alt="image" width="650">


### Nuxeo Server Configuration

Nuxeo Server needs to identify which lambda function to call for the picture conversion. This is done by adding the parameter `nuxeo.lambda.image.conversion` in the Nuxeo server configuration file [nuxeo.conf](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_1010_configuration-parameters-index-nuxeoconf_index) and giving it a value to your function (`test_nuxeoPictureConversion` in our example).

## Monitor the Lambda Function Activity

In order to see how the lambda function is running, click on the **Monitoring** tab of your AWS Lambda function.

On your Nuxeo server, when you import or create any picture, Nuxeo should convert successfully the different renditions and you should observe a pick of activity on the **Invocation count** and the **Invocation duration** diagram:

<img src="images/nx_lambda_invocation.png" alt="image" width="350">
