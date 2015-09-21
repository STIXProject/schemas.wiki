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

**Wunder**: It's probably heretical to say this, but is it actually a requirement? I could imagine not having a standard validation capability and leaving it to the tools to make a best effort. That said, as a way to encode the format rules it would certainly be desirable, so given that IMO this item should be a SHOULD, not a MUST.

**Barnum**: This seems like a pretty important criteria if we are striving for verifiable interoperability.

### 3. Speed and Scalability (MUST)

The MTI format MUST be scalable to the level identified by the TC.

#### Discussion

**Wunder**: We need to define what level of scale we care about supporting in the MTI specification, but I haven't seen any numbers other than what TAXII put together.

**Barnum**: I would argue that this factor is completely use case dependent. Different use cases would have different requirements for speed and scalability. For choosing an MTI, I think the key question for this factor would be determining the threshold (from a speed and scalability perspective) for use cases that an MTI would support and which ones would need alternative forms to support.

### 4. Human-Readability (SHOULD)

The MTI format SHOULD be a human-readable text format. This allows for easy debugging and usage of the format outside of tools when necessary.

#### Discussion

**Wunder**: IMO this is a nice-to-have but not a requirement. Human readable formats are much easier to debug, but IMO usage of the binding outside of tools is not something we should aim for.

**Barnum**: Aligned to but not exactly the same as "human readability" is the potential advantage of a structured text-based format to support very simple transformations and filtering (e.g. markings-based tear lines) of content. Maybe this is a separate factor but seems heavily related here so I did not create a new factor.

### 5. Query Capability (SHOULD)

The MTI format SHOULD support some kind of standard document query capability (e.g. XPath).

#### Discussion

**Wunder**: I'm not sure whether this is actually a requirement or even a nice-to-have? Currently the only place it's used is in profiles and in data markings, two of the most complicated parts of STIX/CybOX. Maybe this is one of those things we should toss aside for simplicity's sake?

**Barnum**: I think this should stay here as a SHOULD. The whole point of the STIX language and any serialization format is to support the real world CTI use cases. The need to query STIX content is a key part of the real-world use cases not an artificial requirement added by the language itself. As such I don't think the factor can be discarded for simplicity's sake.

### 6. Extension Capability (SHOULD)

The MTI format SHOULD support replaceable types (i.e. extensions). For example, the test mechanism construct would need to support Snort, YARA, OpenIOC, etc.

#### Discussion

**Wunder**: I don't know whether any formats wouldn't support this, but it's worth explicitly listing it if we expect the high-level model to leverage this capability.

**Barnum**: I would assert that this should be a MUST rather than a SHOULD.

### 7. Backwards-Compatibility (MAY)

The MTI format MAY be backwards-compatible with previous versions of STIX, CybOX, and TAXII. This would allow for easier upgrade paths.

#### Discussion

**Wunder**: Since the previous versions were XML, this is an argument for XML. Continuity is a good thing.

## Format Analysis

### XML

**PRO**  
* Strong cross-language support
* Strong tooling support (e.g. JAXB)
* Strong ecosystem of supporting standards/capabilities (e.g. XSLT, XPATH, XPOINTER, XQUERY)
* Strong/powerful schema validation language(s)
* Human-readable
* More natural to work with for many developers (enterprise, government)

**CON**
* Large size (unless you use [EXI](http://www.w3.org/XML/EXI/), which is not human-readable and has much worse tool/language support)
* Powerful schema allows for complicated schema (elements vs. attributes, namespaces, xsi:type, etc.)
* Somewhat difficult to work with in its raw form

#### Discussion

Wunder: One option we should consider is greatly simplifying the set of XML Schema constructs we actually use. For example, we could consider developing a binding to XML that only uses elements (no attributes), doesn't use namespaces, doesn't use `xsi:type`, etc. This would greatly simplify the XML that we use while maintaining the ability to use XML's great tool support and providing (some) backwards compatibility (though most everything would need to be rewritten, at least it's the same base technology).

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

**Wunder**: IMO it would be nice to see some examples of equivalent constructs in XML and JSON (and XML Schema and JSON schema). I think Intelworks or someone else had converted some of STIX 1.2 over, can we link to that as an example? Did it have JSON schema?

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

**Wunder**: I find binary protocols more compelling as alternative bindings than as an MTI binding. I think using a binary protocol is unnecessary for a lot of CTI traffic and would be a barrier to adoption because developers aren't as familiar with it.

## Conclusions

**Wunder**: If you were to ask me the format that I prefer to use personally knowing what I know now it would be JSON: it's MUCH easier to work with in the languages I use and because it's so much less powerful in XML it's easier to stay simple and focus on what you want to say rather than encoding things perfectly to support validation. The two big downsides of JSON are that JSON schema is less reliable than XML schema and that tooling support in enterprise/government products are much better in XML. So I would not be upset if XML were chosen.