# General clarifications and enhancements

This page lists some general clarifications an minor enhancements to the Schematron standard.  

## Clarify behavior of `pattern/@documents`

**Issue(s):** [#21](../issues/21)

**Description:** It is unclear how a Schematron processor  should resolve a relative value for the `pattern/@documents` attribute. 

**Proposed resolution:** Change the text of specification section 5.4.10 to:

The optional documents attribute provides IRIs of the subordinate documents the rule contexts are relative to. If the expression evaluates to more than one IRI, then the pattern is sought in each of the documents. Relative IRIs are resolved to the base IRI of the original instance document. The documents attribute is evaluated in the context of the original instance document root.


## Clarify difference or align `title` and `p` contents 

**Issue(s):** [#20](../issues/20)

**Description:** 

The  `<title>` and `<p>` Schematron elements have different models for no directly apparent reason.

* The `<p>` element follows the usual rules for mixed text in Schematron. It allows foreign attributes/elements and `<dir>`, `<span>` and `<emph>` 
* The `<title>` element only allows `<dir>` and does not allow foreign attributes/elements.


**Proposed resolution:** 

Define `<title>` the same as the current definition of `<p>`.


## Expansion of abstract pattern parameters in diagnostics and properties text 

**Issue(s):** [#19](../issues/19) [#10](../issues/10)

**Description:** 

**Proposed resolution:** 


## Resolve error in section 3.13

**Issue(s):** [#18](../issues/18)

**Description:** 

Section 3.13 of the 2020 specification reads:

> **pattern** unordered collection of rules (3.18) with an optional identifier and ancillary information

This is add odds with section 6.5 clause 4 and 5. The order of rules in a pattern does matter.

**Proposed resolution:** 

Change section 3.13 to

> **pattern** _unordered_ collection of rules (3.18) with an optional identifier and ancillary information


## Resolve error in section 3.1

**Issue(s):** [#17](../issues/17)

**Description:** 

**Proposed resolution:** 


## Define in-scope variables for property expansion

**Issue(s):** [#13](../issues/13)

**Description:** 

**Proposed resolution:** 


## Enhance `flag` attribute

**Issue(s):** [#12](../issues/12)

**Description:** 

**Proposed resolution:** 


## Define whether a rule `<extends href="…">` must be abstract

**Issue(s):** [#9](../issues/9)

**Description:** 

**Proposed resolution:** 


## Define resolution of relative base URI references for inserted content 

**Issue(s):** [#2](../issues/2)

**Description:** 

**Proposed resolution:** 
