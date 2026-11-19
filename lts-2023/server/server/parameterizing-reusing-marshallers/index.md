---
"ft:title": "Parameterizing and Reusing Marshallers"
"ft:originId": "nuxeo_nxdoc_2023_parameterizing-reusing-marshallers_index"
---
<!-- source: nxdoc\2023\parameterizing-reusing-marshallers\index.html -->

The Nuxeo Platform marshalling service provides a rendering context. This context allows you to parametrize your JSON marshallers. For example you can decide to add a parameter which tells your marshaller to fetch or not some parts of the rendered object.

### Usages

This context is managed by the class `org.nuxeo.ecm.core.io.registry.context.RenderingContext`. A helper is provided to easily create a context: `org.nuxeo.ecm.core.io.registry.context.RenderingContext.CtxBuilder`.

When the marshalling service is used from JAX-RS, the context is filled with:

- The Nuxeo URL
- The client locale
- The given [HTTP headers](https://docs.hyland.com/access?ft:originId=nuxeo_nxdoc_2023_special-http-headers_index)
- The GET parameters
- The Java Request attributes

If you add parametrized behaviors to your marshaller, it is then customizable by the end-user application using the corresponding parameter in headers or in GET parameters.

Parametrize the description and add the product's URL

```
@Setup(mode = SINGLETON, priority = Priorities.REFERENCE)
public class ProductJsonWriter extends AbstractJsonWriter<Product> {
    public void write(Product product, JsonGenerator jg) throws IOException {
        jg.writeStartObject();
        jg.writeNumberField("ref", product.getReference());
        if (ctx.getBooleanParameter("loadProductDescription")) {
            jg.writeStringField("desc", product.getDescription());
        }
        String url = ctx.getBaseUrl() + "/productApp/product/ref/" + product.getReference();
        jg.writeStringField("url", url);
        jg.writeEndObject();
    }
}
```

You can send the parameters using HTTP GET parameter or HTTP header (useful for POST/PUT/DELETE results).

Curl calls

```
$ curl -X GET 'http://NUXEO_SERVER/nuxeo/site/productApp/product/ref/10001?loadProductDescription=true'
$ curl -X GET -H 'loadProductDescription:true' 'http://NUXEO_SERVER/nuxeo/site/productApp/product/ref/10001'
```

You can also use the rendering context from the server side using the `CtxBuilder`.

MarshallingRegistry - Java-to-JSON

```
Product product = ...;
RenderindContext ctx = CtxBuilder.param("loadProductDescription", Boolean.TRUE).get();
String json = MarshallerHelper.objectToJson(product, ctx);
```

Finally, you can force the value of a parameter on the server side by overriding the rendering context used to produce the response.

Use marshallers

```
@GET
@Produces(MediaType.APPLICATION_JSON)
public Product doGet(@Context HttpServletRequest request) {
    Product product;
    // get the product ... and configure output
    RenderindContext ctx = CtxBuilder.param("loadProductDescription", Boolean.TRUE).get();
    request.setAttribute(CTX_KEY, ctx);
    return product;
}
private static final String CTX_KEY = "_STORED_GENERATED_RENDERING_CONTEXT";
```

### RenderingContext API

#### Setting/Getting the Nuxeo Base URL

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Web context usage</th>
<th>Retrieved from the HTTP call</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Server side usage</strong></td>
<td>ctx = CtxBuilder.base(&quot;<a href="http://server/nuxeo">http://server/nuxeo&quot;).get()</a>;</td>
</tr>
<tr>
<td><strong>Use from marshallers</strong></td>
<td>String url = ctx.getBaseUrl();</td>
</tr>
</tbody>
</table>

#### Setting/Getting the Current Locale

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Web context usage</th>
<th>Retrieved from the end-user&#x27;s browser</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Server side usage</strong></td>
<td>ctx = CtxBuilder.locale(Locale.FRENCH).get();</td>
</tr>
<tr>
<td><strong>Use from marshallers</strong></td>
<td>Locale locale = ctx.getLocale();</td>
</tr>
</tbody>
</table>

#### Delivering/Using a CoreSession to/in Marshallers

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Web context usage</th>
<th>Retrieved from the WebContext, or from a document or created from a <code>nxrepository</code> parameter or created from a Repository header.</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Server side usage</strong></td>
<td>CoreSession session = ...; ctx = CtxBuilder.session(session).get();</td>
</tr>
<tr>
<td><strong>Use from marshallers</strong></td>
<td>The try-resource statement ensure the session would be closed if it&#x27;s necessary <br>  try (SessionWrapper wrapper = ctx.getSession(document)) {CoreSession session = wrapper.getSession(); }   try (SessionWrapper wrapper = ctx.getSession(null)) {CoreSession session = wrapper.getSession(); }</td>
</tr>
</tbody>
</table>

#### Setting/Getting Any Parameter

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Web context usage</th>
<th>URL: <ul><li><code>.../some-url?paramName=paramValue</code></li></ul> HTTP Header: <ul><li><code>paramName:paramValue</code></li></ul></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Server side usage</strong></td>
<td>ctx = CtxBuilder.param(&quot;paramName&quot;, &quot;paramValue&quot;).get();   ctx.setParameterValues(&quot;paramName&quot;, &quot;paramValue&quot;);</td>
</tr>
<tr>
<td><strong>Use from marshallers</strong></td>
<td>Object o = ctx.getParameter(&quot;paramName&quot;);   List&lt;Object&gt; list = ctx.getParameters(&quot;paramName&quot;);   boolean b = ctx.getBooleanParameter(&quot;paramName&quot;);</td>
</tr>
</tbody>
</table>

#### Loading Some Document Properties

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Web context usage</th>
<th>URL: <ul><li><code>.../some-url?properties=*</code></li> <li><code>.../some-url?properties=dublincore,file</code></li> <li><code>.../some-url?properties=dublincore&amp;properties=file</code></li></ul> HTTP Header: <ul><li><code>properties:*</code></li> <li><code>properties:dublincore,file</code></li></ul></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Server side usage</strong></td>
<td>ctx = CtxBuilder.properties(&quot;*&quot;).get();   ctx = CtxBuilder.properties(&quot;dublincore&quot;, &quot;file&quot;).get();   ctx.setParameterValues(&quot;properties&quot;, &quot;dublincore&quot;, &quot;file&quot;);</td>
</tr>
<tr>
<td><strong>Use from marshallers</strong></td>
<td>Set&lt;String&gt; properties = ctx.getProperties();</td>
</tr>
</tbody>
</table>

#### Loading Additional Parts of an Object Whose entity-type Is 'objectType'

The corresponding behavior depends on the marshaller.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Web context usage</th>
<th>URL: <ul><li><code>.../some-url?fetch.objectType=part1,part2</code></li> <li><code>.../some-url?fetch.objectType=part1&amp;fetch.objectType=part2</code></li></ul> HTTP Header: <ul><li><code>X-NXfetch.objectType:part1,part2</code></li></ul></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Server side usage</strong></td>
<td><strong>Only for documents</strong>  ctx = CtxBuilder.fetchInDoc(&quot;part1&quot;, &quot;part2&quot;).get();   ctx = CtxBuilder.fetch(&quot;objectType&quot;, &quot;part1&quot;, &quot;part2&quot;).get();   ctx.setParameterValues(&quot;fetch.objectType&quot;, &quot;part1&quot;, &quot;part2&quot;);</td>
</tr>
<tr>
<td><strong>Use from marshallers</strong></td>
<td>Set&lt;String&gt; toLoad = ctx.getFetched(&quot;objectType&quot;);</td>
</tr>
</tbody>
</table>

#### Enabling Enricher for an objectType

The enricher will contribute to the object marshalling. The object marshaller must extend `ExtensibleEntityJsonWriter`. The given enricher name must match an existing enricher for this object type.

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Web context usage</th>
<th>URL: <ul><li><code>.../some-url?enrichers.objectType=children,acl</code></li> <li><code>.../some-url?enrichers.objectType=children&amp;enrichers.objectType=acl</code></li></ul> HTTP Header: <ul><li><code>X-NXenrichers.objectType:children,acl</code></li></ul></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Server side usage</strong></td>
<td><strong>Only for documents</strong>  ctx = CtxBuilder.enrichDoc(&quot;children&quot;, &quot;acl&quot;).get();   ctx = CtxBuilder.enrich(&quot;objectType&quot;, &quot;children&quot;, &quot;acl&quot;).get();   ctx.setParameterValues(&quot;enrichers.objectType&quot;, &quot;children&quot;, &quot;acl&quot;);</td>
</tr>
<tr>
<td><strong>Use from marshallers</strong></td>
<td>Set&lt;String&gt; enricherToActivate = ctx.getEnrichers(&quot;objectType&quot;);</td>
</tr>
</tbody>
</table>

#### Translating Some Part of an Object Which May Contains Some l10n Key

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Web context usage</th>
<th>URL: <ul><li><code>.../some-url?translate.objectType=elementToTranslate</code></li></ul> HTTP Header: <ul><li><code>X-NXtranslate.objectType:elementToTranslate</code></li></ul></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Server side usage</strong></td>
<td>ctx = CtxBuilder.translate(&quot;objectType&quot;, &quot;elementToTranslate&quot;).get();   ctx.setParameterValues(&quot;translate.objectType&quot;, &quot;elementToTranslate&quot;);</td>
</tr>
<tr>
<td><strong>Use from marshallers</strong></td>
<td>Set&lt;String&gt; toTranslate = ctx.getTranslated(&quot;objectType&quot;);</td>
</tr>
</tbody>
</table>

#### Controlling the Aggregation Depth

Available values are: root for no aggregation, children for 1 level, max for 2 levels. Default value is 'children'. See next chapter for more details

<table width="75%" border="1" cellpadding="10" cellspacing="0">
<thead>
<tr>
<th>Web context usage</th>
<th>URL: <ul><li><code>.../some-url?depth=children</code></li></ul> HTTP Header: <ul><li><code>depth:children</code></li></ul></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Server side usage</strong></td>
<td>ctx = CtxBuilder.depth(DepthValues.children).get();   ctx.setParameterValues(&quot;depth&quot;, &quot;children&quot;);</td>
</tr>
<tr>
<td><strong>Use from marshallers</strong></td>
<td>try (Closeable resource = ctx.wrap().controlDepth().open()) { // call another marshaller } catch (MaxDepthReachedException e) { // do not load properties }</td>
</tr>
</tbody>
</table>

### Aggregating Marshallers and Avoiding Infinite Loops

Let's take an example. We created two classes, `Product` and `Category`. And we'd like to marshall them as JSON.

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/parameterizing-reusing-marshallers/Marshalling example UML - New Page.png" alt="image" width="500"> -->

When loading a category, we'd like to be able to get the corresponding products.

Custom JSON

```
@Setup(mode = Instantiations.SINGLETON, priority = Priorities.REFERENCE)
public class CategoryJsonWriter extends AbstractJsonWriter<Category> {
    public void write(Category category, JsonGenerator jg) throws IOException {
        jg.writeStartObject();
        jg.writeNumberField("ref", category.getReference());
        jg.writeStringField("desc", category.getDescription());
        if (ctx.getFetched("category").contains("products")) {
            jg.writeArrayFieldStart("products");
            for (Product product: product.getProducts()) {
                // delegates the marshalling to Nuxeo
                writeEntity(product);
            }
            jg.writeEndArray();
        }
        jg.writeEndObject();
    }
}
```

Curl calls

```
$ curl -X GET 'http://NUXEO_SERVER/nuxeo/site/productApp/category/ref/12?fetch.category=products'
```

When loading a product, we'd like to be able to get the corresponding categories.

Custom JSON

```
@Setup(mode = Instantiations.SINGLETON, priority = Priorities.REFERENCE)
public class ProductJsonWriter extends AbstractJsonWriter<Product> {
    public void write(Product product, JsonGenerator jg) throws IOException {
        jg.writeStartObject();
        jg.writeNumberField("ref", product.getReference());
        jg.writeStringField("desc", product.getDescription());
        if (ctx.getFetched("product").contains("categories")) {
            jg.writeArrayFieldStart("categories");
            for (Category category: product.getCategories()) {
                // delegates the marshalling to Nuxeo
                writeEntity(category);
            }
            jg.writeEndArray();
        }
        jg.writeEndObject();
    }
}
```

Curl calls

```
$ curl -X GET 'http://NUXEO_SERVER/nuxeo/site/productApp/category/ref/12?fetch.product=categories'
```

This works fine. But if we want to get both product's categories and category's products, there's a real risk to get an infinite loop. Or at least to get a very huge amount of JSON (if the category-product graph has no cycle).

Curl calls

```
$ curl -X GET 'http://NUXEO_SERVER/nuxeo/site/productApp/category/ref/12?fetch.product=categories&fetch.category=products'
```

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/parameterizing-reusing-marshallers/Marshalling example loops - New Page 1.png" alt="image" width="500"> -->

To manage this case, we could use a counter put in the context but this will not work in most case because the counter will manage the first "line" of marshaller and disable the others: that's due to the processing which follows a "Depth First Search".

<!-- <img src="https://doc.nuxeo.com/assets/nxdoc/2023/parameterizing-reusing-marshallers/Marshalling example loops - New Page 2.png" alt="image" width="500"> -->

The Nuxeo Platform provides a specific object to wrap the depth control in each "crossing line". Each time you call another marshaller, you should use it.

Custom JSON

```
@Setup(mode = Instantiations.SINGLETON, priority = Priorities.REFERENCE)
public class CategoryJsonWriter extends AbstractJsonWriter<Category> {
    public void write(Category category, JsonGenerator jg) throws IOException {
        jg.writeStartObject();
        jg.writeNumberField("ref", category.getReference());
        jg.writeStringField("desc", category.getDescription());
        // control the graph depth
        try (Closeable resource = ctx.wrap().controlDepth().open()) {
            if (ctx.getFetched("category").contains("products")) {
                jg.writeArrayFieldStart("products");
                for (Product product: product.getProducts()) {
                    // delegates the marshalling to Nuxeo
                    writeEntity(product);
                }
                jg.writeEndArray();
            }
        } catch (MaxDepthReachedException e) {
            // do not load products
        }
        jg.writeEndObject();
    }
}
```

The max depth is controlled by the `depth` parameter in the rendering context. The default value for depth is `children`.

Depth values: If we get a product -> its categories -> their products ...

- **root**: No category will be loaded, just the first product.
- **children**: The product is loaded with its categories.
- **max**: The product is loaded, its categories also, and their products.

The only way to load more data is to avoid the use of depth control (which is bad!).

!!! Note
    Each existing Nuxeo writer/enricher, which may use another marshaller, uses the depth's control.
