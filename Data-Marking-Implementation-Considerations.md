# Introduction
In STIX, [data markings](http://stixproject.github.io/documentation/concepts/data-markings) are used to mark specific pieces of information with some information. In many cases that information is handling instructions, classifications, or terms of use but in reality the data markings structure can be used to mark the data with anything. For example, data markings could be used to indicate that the STIX document is part of an exercise and is not actual production data.

# XPath: Defining Scope
In its current form, the scope of markings is defined by the `Controlled_Structure` field which conveys said scope via an `XPath`(http://www.w3.org/TR/xpath/) selector. XPaths can be used to address particular parts of an XML document through the definition and evaluation of a [location path](http://www.w3.org/TR/xpath/#location-paths) against a context node found within the XML document.

## Node Types
The XPath data model specification defines [seven types of nodes](http://www.w3.org/TR/xpath/#data-model) which can be addressed via an XPath location path.

### Examples
The following selector evaluation results should be expected when run against the XML document.

```xml
<Foo xmlns="http://example.com/foo">
    <!-- This Foo instance is for demonstration purposes only! -->
    <Bar id='Test' some="thing">Hi</Bar>
    <Bar id='AnotherTest' encoding="utf-8"><![CDATA[TESTTEST]]></Bar>
</Foo>
```

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">XPath Selector</th>
    <th class="tg-031e">len(node-set())</th>
    <th class="tg-031e">Returned Nodes</th>
  </tr>
  <tr>
    <td class="tg-031e">//node()</td>
    <td class="tg-031e">10</td>
    <td class="tg-031e">
        <ul>
	    <li>Element: <code>Foo</code></li>
	    <li>Text: Whitespace before comment</li>
	    <li>Comment: "This Foo instance..."</li>
	    <li>Text: Whitespace before <code>Bar</code>element</li>
    	    <li>Element: <code>Bar</code></li>
	    <li>Text: The "Hi" within <code>Bar</code></li>
	    <li>Text: Whitespace before second <code>Bar</code></li>
	    <li>Element: The second <code>Bar</code></li>
	    <li>Text: The <code>cdata</code> text within <code>Bar</code></li>
	    <li>Text: Whitespace (newline) before closing <code>&lt;/Foo&gt;</li>
        <ul>
    </td>
  </tr>
  <tr>
    <td class="tg-031e">//text()</td>
    <td class="tg-031e"></td>
    <td class="tg-031e"></td>
  </tr>
  <tr>
    <td class="tg-031e">//@*</td>
    <td class="tg-031e"></td>
    <td class="tg-031e"></td>
  </tr>
  <tr>
    <td class="tg-031e">//comment()</td>
    <td class="tg-031e"></td>
    <td class="tg-031e"></td>
  </tr>
  <tr>
    <td class="tg-031e">//namespace::node()</td>
    <td class="tg-031e"></td>
    <td class="tg-031e"></td>
  </tr>
  <tr>
    <td class="tg-031e"></td>
    <td class="tg-031e"></td>
    <td class="tg-031e"></td>
  </tr>
  <tr>
    <td class="tg-031e"></td>
    <td class="tg-031e"></td>
    <td class="tg-031e"></td>
  </tr>
</table>
