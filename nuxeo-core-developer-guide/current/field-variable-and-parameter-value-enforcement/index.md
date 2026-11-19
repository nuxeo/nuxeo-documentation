---
"ft:title": "Field, Variable and Parameter Value Enforcement"
"ft:originId": "nuxeo_corg_field-variable-and-parameter-value-enforcement_index"
---
<!-- source: corg\field-variable-and-parameter-value-enforcement\index.html -->

Assertions on variables and parameters

**This page is a work in progress**: it will address the recommended solution to check for field, variable and parameter values. How to express and check that some can or cannot be null; how to mark security sensitive parameters; ...

### Programming With Assertions (aka assert statements)

See [http://docs.oracle.com/javase/7/docs/technotes/guides/language/assert.html](http://docs.oracle.com/javase/7/docs/technotes/guides/language/assert.html)

There are many situations where it is good to use assertions, including:

- [Internal Invariants](http://docs.oracle.com/javase/7/docs/technotes/guides/language/assert.html#usage-invariants)
- [Control-Flow Invariants](http://docs.oracle.com/javase/7/docs/technotes/guides/language/assert.html#usage-control)
- [Preconditions, Postconditions, and Class Invariants](http://docs.oracle.com/javase/7/docs/technotes/guides/language/assert.html#usage-conditions)

There are also situations where you should *not* use them:

- Do *not* use assertions for argument checking in public methods.
- Do *not* use assertions to do any work that your application requires for correct operation.
