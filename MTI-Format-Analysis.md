## Background

This page captures a trade-off analysis for the CTI TC's consensus MTI format which is intended to be adopted by the STIX SC, the CybOX SC, and potentially the TAXII SC. Per the mailing list discussion, the proposal is:

* Each specification will be defined as a high-level data model
* Additionally, one and only one binding specification to a serialization format will be identified and standardized as "mandatory to implement"
* Zero or more alternative specifications could be identified and standardized as alternative bindings if there is sufficient interest

## Evaluation Criteria

### 1. Language Support (MUST)

The MTI format MUST be supported across a wide variety of languages, minimally Python, Java, and C#. The more the better, though.

#### Discussion

None yet.

### 2. Schema Validation (MUST)

The MTI format MUST allow for instance documents/messages to be validated against a pre-defined schema that encodes rules for the format.

#### Discussion

Wunder: Is this actually a requirement? I could imagine not having an automated validation capability and leaving it to the tools to validate what comes in. That said, as a way to encode the format rules it would certainly be desirable.

### 3. Speed and Scalability (MUST)

The MTI format MUST be scalable to the level identified by the TC.

#### Discussion

Wunder: what level do we care about here?

### 4. Human-Readability (SHOULD)

The MTI format SHOULD be a human-readable text format. This allows for easy debugging and usage of the format outside of tools when necessary.

#### Discussion

Wunder: IMO this is a nice-to-have but not a requirement, mainly because it makes it so much easier to debug (not for usage outside of tools).

### 5. Query Capability (SHOULD)

The MTI format SHOULD support some kind of standard query capability (e.g. XPath).

#### Discussion

Wunder: I'm not sure whether this is actually a requirement or even a nice-to-have? Currently the only place it's used is in profiles and in data markings, two of the most complicated parts of STIX/CybOX.

### 6. Extension Capability (SHOULD)

The MTI format SHOULD support replaceable types (i.e. extensions). For example, the test mechanism construct would need to support Snort, YARA, OpenIOC, etc.

#### Discussion

Wunder: I'm not sure whether this is actually a requirement or even a nice-to-have? Currently the only place it's used is in profiles and in data markings, two of the most complicated parts of STIX/CybOX.

### 7. Backwards-Compatibility (MAY)

The MTI format MAY be backwards-compatible with previous versions of STIX, CybOX, and TAXII. This would allow for easier upgrade paths.

#### Discussion

Wunder: Since the previous versions were XML, this is a (small) argument for XML.

## Format Analysis

### XML

XML is the same format that historic versions of STIX, TAXII, and CybOX support.

**PRO**  
* Strong cross-language support
* Strong tooling support (e.g. JAXB)
* Strong/powerful schema validation language(s)
* Human-readable
* More natural to work with for many developers (enterprise, government)

**CON**
* Large size (unless you use [EXI](http://www.w3.org/XML/EXI/), which is not human-readable)
* Powerful schema allows for complicated schema (elements vs. attributes, namespaces, xsi:type, etc.)
* Somewhat difficult to work with in its raw form

#### Discussion

Wunder: One option we should consider is greatly simplifying the set of XML Schema constructs we actually use. For example, we could consider developing a binding to XML that only uses elements (no attributes), does not use namespaces, does not use `xsi:type`, etc. This would greatly simplify the XML that we use while maintaining the ability to use XML's great tool support and providing (some) backwards compatibility (though most everything would need to be rewritten, at least it's the same base technology).

### JSON

**PRO**  
* Strong cross-language support (equal to XML)
* Medium-strong tooling support (somewhat worse than XML, but by no means bad)
* [Schema validation language](http://json-schema.org/). It has some overlap with XML schema but supports less in some ways and more in other ways.
* Human-readable
* Simpler to work with than XML or many other formats (maps easier to many programming language constructs)
* More natural to work with for many developers (web developers, startups, etc)
* Less verbose than XML

**CON**
* JSON Schema is not standard and therefore tool support may be inconsistent
* Would require tech stack refresh from legacy STIX/CybOX/TAXII XML
* Not as compressed as binary format

#### Discussion

Wunder: This is my preferred format due to its combination of simplicity, natural language support (better than XML IMO), schema support, and human readability (for debugging).

### Binary Format

**Wunder: Please break apart into thrift, protobuf, etc. if you have the expertise. I don't**

**PRO**  
* Varying cross-language support
* Varying tool support
* Most have strong validation of message types
* Much smaller and faster than XML or JSON (citation needed)

**CON**
* Not as natural for developers to work with
* Somewhat of a holy war between different formats
* Not human readable

#### Discussion

Wunder: I find binary protocols more compelling as alternative bindings than as an MTI binding. I think using a binary protocol is unnecessary for a lot of CTI traffic and would be a barrier to adoption because developers aren't as familiar with it.