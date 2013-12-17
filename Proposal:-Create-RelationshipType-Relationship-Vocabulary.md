**Status**: Open
**Comment Period Closes**: TBD
**Affects Backwards Compatibility**: NO  
**Relevant Issue**: https://github.com/STIXProject/schemas/issues/4

#### Background Information
The Relationship vocabulary is used within the ```Relationship``` field of the ```GenericRelationshipType``` to allow producers to describe the nature of a relationship between STIX components. This field is present in STIX 1.0.1 and is a controlled vocabulary type however no vocabulary has been defined.

#### Proposal

We should develop a vocabulary for representing the nature of relationships between STIX components. That vocabulary will become the default for the ```GenericRelationshipType/Relationship``` field.  Due to the number of places this field will be used it is likely that we will want to develop more than one vocabulary.

The following represents a possible list of STIX components and related components where vocabulary could be defined:

<table>
<tr><th>Component</th><th>Related Component</th></tr>
<tr><td rowspan="4">Campaign</td><td>Campaign</td></tr>
<tr><td>Incident</td></tr>
<tr><td>TTP</td></tr>
<tr><td>Threat Actor</td></tr>
</table>
<table>
<tr><th>Component</th><th>Related Component</th></tr>
<tr><td rowspan="5">Indicator</td><td>Indicator</td></tr>
<tr><td>Campaign</td></tr>
<tr><td>TTP</td></tr>
<tr><td>Observable</td></tr>
<tr><td>Course of Action</td></tr>
</table>
<table>
<tr><th>Component</th><th>Related Component</th></tr>
<tr><td rowspan="1">Observable</td><td>Observable</td></tr>
</table>
<table>
<tr><th>Component</th><th>Related Component</th></tr>
<tr><td rowspan="3">Threat Actor</td><td>Threat Actor</td></tr>
<tr><td>Campaign</td></tr>
<tr><td>TTP</td></tr>
</table>
<table>
<tr><th>Component</th><th>Related Component</th></tr>
<tr><td rowspan="2">TTP</td><td>TTP</td></tr>
<tr><td>Exploit Target</td></tr>
</table>
<table>
<tr><th>Component</th><th>Related Component</th></tr>
<tr><td rowspan="4">Incident</td><td>Incident</td></tr>
<tr><td>Threat Actor</td></tr>
<tr><td>Course of Action</td></tr>
<tr><td>Indicator</td></tr>
</table>
<table>
<tr><th>Component</th><th>Related Component</th></tr>
<tr><td rowspan="1">Exploit Target</td><td>Course of Action</td></tr>
</table>

The created vocabulary will be added to the ```stix_default_vocabularies.xsd``` file using the same structure as existing vocabularies and the schema annotations for the ```GenericRelationshipType/Relationship``` field will be updated to suggest the new vocabulary as the default.

An XML example could look like the following:
```xml
<ttp:TTP id="example-1" xsi:type="ttp:TTPType">
  <!-- snip -->
  <TTP:Exploit_Targets>
    <TTP:Related_Exploit_Target>
      <stixCommon:Relationship>Targets Vulnerability</stixCommon:Relationship>
      <stixCommon:Confidence>
        <stixCommon:Value xsi:type="stixVocabs:HighMediumLowVocab-1.0">High</stixCommon:Value>
      </stixCommon:Confidence>
      <stixCommon:Exploit_Target idref="example-2"/>
    </TTP:Related_Exploit_Target>
  </TTP:Exploit_Targets>
</ttp:TTP>
```

#### Impact
There is no compatibility impact expected to this change. Producers can use the new vocabulary as they choose and consumers can accept it or continue to accept free-form text as before.

#### Requested Feedback

1. Which relationship vocabs would be most useful to define?
1. What suggested vocabulary should be used to define those relationships deemed useful?