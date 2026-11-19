---
"ft:title": "How to Debug a Test Run with Maven"
"ft:originId": "nuxeo_corg_how-to-debug-a-test-run-with-maven_index"
---
<!-- source: corg\how-to-debug-a-test-run-with-maven\index.html -->

Due to different class loading rules and test order, test results might change if you run them inside Eclipse or with Maven. Note however that such cases raise an issue in the way the tests are written.

### Using Eclipse to debug tests run with Maven

To debug the `MySuperClassTest` class:

1. Start the Maven test for this class only, in debug mode:

        mvn -Dtest=MySuperClassTest -Dmaven.surefire.debug test

    The test will wait for Eclipse to connect.

2. Open the **Debug Configuration** in Eclipse and set up a remote application on port 5005. Run the configuration. The test will resume. You can use break points and all the usual features of Eclipse debugging.

More information is available on the [maven-surefire-plugin page](http://maven.apache.org/plugins/maven-surefire-plugin/index.html).

**About Nuxeo**

Nuxeo, developer of the leading Content Services Platform, is reinventing [enterprise content management](https://www.nuxeo.com/products/enterprise-content-management/?utm_source=2019%20Forrester%20ECM%20CP%20Wave&utm_medium=press%20release&utm_campaign=2019%20Forrester%20ECM%20CP%20Wave) (ECM) and [digital asset management](https://www.nuxeo.com/solutions/dam-digital-asset-management/?utm_source=2019%20Forrester%20ECM%20CP%20Wave&utm_medium=press%20release&utm_campaign=2019%20Forrester%20ECM%20CP%20Wave) (DAM). Nuxeo makes it easy to build smart content applications that enhance customer experiences, improve decision making, and accelerate products to market.

Its cloud-native, low-code platform has been deployed by large enterprises worldwide. Customers like Electronic Arts, TBWA, ABN AMRO, and CVS have used Nuxeo's technology to transform the way they do business. Founded in 2000, the company is based in New York with offices across the United States, Europe, and Asia. Learn more at [www.nuxeo.com](https://www.nuxeo.com/?utm_source=2019%20Forrester%20ECM%20CP%20Wave&utm_medium=press%20release&utm_campaign=2019%20Forrester%20ECM%20CP%20Wave).
