# Query Binding

This page lists the enhancements and proposals related to the Schematron Query Binding feature.

## Define all query bindings (or remove undefined ones)

**Issue(s):** [#6](../issues/6)

**Description:** 

The current standard reserves a number of query language binding names in section 6.4. Some query language binding names are left undefined: 
  * `xpath`
  * `xpath31`
  * `xquery`
  * `xquery3`
  * `xquery31`
 
This is also done seemingly inconsistent: `xpath2` and `xpath3` are defined but `xpath` and `xpath31` are not. 

**Proposed resolution:** 

Remove the unused/undefined query language binding names from the standard.  

## Remove deprecated query language bindings

**Issue(s):** [#26](../issues/26)

**Description**

There are several query language bindings defined that can be considered deprecated:

* `stx`: The STX initiative never came beyond the “working draft” stage. Its last update was in April 2007. Its ideas found their way into XSLT 3.0.
* `exslt`: EXSLT can be considered outdated (the last change is from 2003). Most if not all of its proposed extensions have found their way into the newer XPath versions.

**Proposed solution:**

Remove deprecated query language bindings from the standard.

## Tighten the definition of the `queryLanguage` attribute

**Issue(s):** [#27](../issues/27)

**Description**

The name of the query language binding, as specified in section 6.4, is defined as _case_insensitive_. XML and XPath are _case-sensitive_. Why is this an exception?

> Implementations which use different query language bindings are encouraged to use one of these names if appropriate: stx, xslt, exslt, xslt2, xslt3, xpath, xpath2, xpath3, xpath31, xquery, xquery3, xquery31. Any mix of upper case and lower case letters in these names is permitted.

**Proposed solution:**

Define the query language name as case-sensitive. Maybe it would make sense to give the `xs:NCName` data type.


## Change default query language binding

**Issue(s):** [#28](../issues/28)

**Description**

The default query language binding is `xslt`. This means you're limited to using XPath 1.0, a standard that can be considered deprecated.

**Proposed solution:**

Change the default query language binding to `xslt3`.

Re-evaluate the default query language binding at every standard update.

## Enhance the XSLT query binding

**Issue(s):** [#4](../issues/4)

**Description:** 

**Proposed resolution:** 