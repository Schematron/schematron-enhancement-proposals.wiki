# Additions

This page lists ideas for more far-reaching additions and enhancements to the Schematron language. Some of these will break the compatibility with the current or previous versions.

## Define a textual format for Schematron

**Issue(s):** [#22](../issues/22), [#23](../discussions/23)

**Description:**

The 'Introduction' in Schematron 2016 includes:

> Considered as a document type, a Schematron schema contains natural-language assertions concerning
> a set of documents, marked up with various elements and attributes for testing these natural-language
> assertions, and for simplifying and grouping assertions.

The ability to write natural-language assertions is a key feature of Schematron. However, the natural-language assertions are written into an XML document, which is an unnatural language to many subject matter experts.

If there is a textual format for Schematron, that could reduce the cognitive load for subject matter experts who are not already familiar with XML and who have limited or no experience with angle brackets, matching start and end tags, or attribute syntax.

**Proposal:** 

[#22](../issues/22) has currently resulted in two proposals:

- Textual format for Schematron that is interchangeable with the XML format, similar to how the Relax NG compact syntax is interchangeable with the Relax NG XML format
- Spreadsheet for capturing the information to be included in the Schematron in a format that is likely to be quite familiar to subject matter experts

## Support chained runs of phases

**Issue(s):** [#16](../issues/16)

**Description:** 

**Proposal:** 


## Support progressive visibility of SVRL inside a schematron schema 

**Issue(s):** [#15](../issues/15)

**Description:** 

**Proposal:** 


## Support partial ordering of execution of patterns in a phase

**Issue(s):** [#14](../issues/14)

**Description:** 

**Proposal:** 


## Change syntax for abstract patterns

**Issue(s):** [#11](../issues/11)

**Description:** 

**Proposal:** 


## Define parameters for abstract patterns

**Issue(s):** [#8](../issues/8)

**Description:** 

**Proposal:** 


## Define a container element for abstract rules

**Issue(s):** [#3](../issues/3)

**Description:** 

**Proposal:** 


## Allow typed variables

**Issue(s):** [#1](../issues/1)

**Description:** 

**Proposal:** 
