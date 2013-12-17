**Status**: Open
**Comment Period Closes**: TBD
**Affects Backwards Compatibility**: NO  
**Relevant Issue**: https://github.com/STIXProject/schemas/issues/4

#### Background Information
The Relationship vocabularies are used within the ```Relationship``` field of ```GenericRelationshipType``` to allow producers to describe the nature of relationships between STIX components. This field is present in STIX 1.0.1 and is a controlled vocabulary type however no vocabularies have been defined.

#### Proposal

We should develop one vocabulary for each STIX component and it's related component in order to represent the nature of relationships between STIX components. These vocabularies will become the default for the ```GenericRelationshipType/Relationship``` field.  Due to the number of potential component relationships that could exist, we need suggestions as to which vocabularies should be developed first, and what values should be contained in those vocabularies.

The following represents a possible list of STIX components and related components where vocabularies could be defined:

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

The created vocabularies will be added to the ```stix_default_vocabularies.xsd``` file using the same structure as existing vocabularies and the schema annotations for the ```GenericRelationshipType/Relationship``` field will be updated to suggest the new vocabularies as the default.

An XML example could look like the following:
```xml
<ttp:TTP id="example-1" xsi:type="ttp:TTPType">
  <!-- snip -->
  <TTP:Exploit_Targets>
    <TTP:Related_Exploit_Target>
      <stixCommon:Relationship xsi:type:"TTPToExploitTargetRelationshipVocab-1.0">Targets</stixCommon:Relationship>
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

1. For which relationships should vocabularies be defined first?
1. What suggested vocabularies should be used to define those relationships?