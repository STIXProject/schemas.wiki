# Introduction
In STIX, [data markings](http://stixproject.github.io/documentation/concepts/data-markings) are used to mark specific pieces of information with some information. In many cases that information is handling instructions, classifications, or terms of use but in reality the data markings structure can be used to mark the data with anything. For example, data markings could be used to indicate that the STIX document is part of an exercise and is not actual production data.

This wiki is intended to describe some of the considerations developers must make when designing a system which applies and evaluates STIX data markings.

# XPath: Defining Scope
In its current form, the scope of markings is defined by the `Controlled_Structure` field which conveys said scope via an [`XPath`](http://www.w3.org/TR/xpath/) selector. XPaths can be used to address particular parts of an XML document through the definition and evaluation of a [location path](http://www.w3.org/TR/xpath/#location-paths) against a context node found within the XML document.

## Example - Marking an Entire Document

The `Controlled_Structure` used in this `STIX_Header` example uses `//node() | //@*` which means that the `Marking` applies to the entire document because the `//node() | //@*` selects every XML node in the document.

```xml
1    <stix:STIX_Header>
2        <stix:Handling>
3            <marking:Marking>
4                <marking:Controlled_Structure>//node() | //@*</marking:Controlled_Structure>
5                <marking:Marking_Structure xsi:type='simpleMarking:SimpleMarkingStructureType'>
6                    <simpleMarking:Statement>Copyright 2014, Acme Inc.</simpleMarking:Statement>
7                </marking:Marking_Structure>
8            </marking:Marking>
9         </stix:Handling>
10    </stix:STIX_Header>
```


## Node Types
The XPath data model specification defines [seven types of nodes](http://www.w3.org/TR/xpath/#data-model) which can be addressed via an XPath location path.

### Examples
The following selector evaluation results should be expected when run against the XML document.

```xml
1   <Foo xmlns="http://example.com/foo">
2        <!-- This Foo instance is for demonstration purposes only! -->
3        <Bar id='Test' some="thing">Hi</Bar>
4        <Bar id='AnotherTest' encoding="utf-8"><![CDATA[TESTTEST]]></Bar>
5   </Foo>
```

<table class="tg">
  <tr>
    <th>XPath Selector</th>
    <th># Nodes</th>
    <th>Returned Nodes</th>
  </tr>
  <tr>
    <td>//node()</td>
    <td>10</td>
    <td>
        <ul>
	    <li>Element (1): <code>Foo</code></li>
	    <li>Text: Whitespace before comment</li>
	    <li>Comment (2): "This Foo instance..."</li>
	    <li>Text: Whitespace before <code>Bar</code>element</li>
    	    <li>Element (3): <code>Bar</code></li>
	    <li>Text (3): The "Hi" within <code>Bar</code></li>
	    <li>Text: Whitespace before second <code>Bar</code></li>
	    <li>Element (4): The second <code>Bar</code></li>
	    <li>Text (4): The <code>cdata</code> text within <code>Bar</code></li>
	    <li>Text: Whitespace (newline) before closing <code>&lt;/Foo&gt;</li>
        <ul>
    </td>
  </tr>
  <tr>
    <td>//@*</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>//text()</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>//comment()</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>//namespace::node()</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>
