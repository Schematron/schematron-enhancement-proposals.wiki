# General clarifications and enhancements

This page lists some general clarifications an minor enhancements to the Schematron standard.  

## Clarify behavior of `pattern/@documents`

**Issues:** [#21](../issues/21)

**Description:** It is unclear how a Schematron processor  should resolve a relative value for the `pattern/@documents` attribute. 

**Proposed resolution:** Change the text of specification section 5.4.10 to:

The optional documents attribute provides IRIs of the subordinate documents the rule contexts are relative to. If the expression evaluates to more than one IRI, then the pattern is sought in each of the documents. Relative IRIs are resolved to the base IRI of the original instance document. The documents attribute is evaluated in the context of the original instance document root.



