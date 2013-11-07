**Status**: Unreleased  
**Comment Period Closes**: TBD  
**Affects Backwards Compatibility**: NO  
**Relevant Issue**: https://github.com/STIXProject/schemas/issues/68

#### Background Information
This proposal concerns the STIX Threat Actor construct. In 1.0.1, there is no field to characterize the sophistication of a threat actor.

#### Proposal

Add a field for representing the sophistication of a threat actor in STIX. This field would be of type ```stixCommon:StatementType```, which is used for many other fields in the Threat Actor construct (```Motivation```, ```Intended_Effect```, and others).

Use of the ```StatementType``` allows you to convey a value in a controlled vocabulary, a description, a confidence, a timestamp the statement was made, and the information source of the statement.

Usage of the field would look something like this:

```
<ta:Threat_Actor>
  <ta:Title>Some Threat Actor</ta:Title>
  <ta:Sophistication>
    <stixCommon:Value xsi:type="vocabs:ThreatActorSophisticationVocab-1.0">APT</stixCommon:Value>
    <stixCommon:Description>This actor is ...</stixCommon:Description>
  </ta:Sophistication>
</ta:ThreatActor>
```

#### Impact
There is no compatibility impact expected. Producers can begin to use the new ```Sophistication``` field and STIX 1.1 consumers can support it or not as they would any other field.

#### Requested Feedback

1. Should we add a ```Sophistication``` field to Threat Actor?
1. Is ```stixCommon:StatementType``` the correct type to use?
1. What values should we use for the controlled vocabulary?