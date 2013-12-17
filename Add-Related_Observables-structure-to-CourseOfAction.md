**Status**: Pending  
**Comment Period Closes**: TBD  
**Affects Backwards Compatibility**: NO  
**Relevant Issue**: https://github.com/STIXProject/schemas/issues/28

#### Background Information
In STIX 1.0.1 the CourseOfAction component contains a ```Structured_COA``` field that is intended to be a parallel to the ```Test_Mechanism``` field in an Indicator: it provides an extension point to represented structured, machine-processable courses of action in a specific format.

CourseOfAction does not currently have a parallel for the ```Observable``` component of ```Indicator```, however, so there is no way to use CybOX to describe a course of action that should be taken in a structured, machine-processable way.

#### Proposal
This proposal suggests adding a field called ```Related_Observables``` to the ```CourseOfAction``` component. This would allow for the expression of the technical details related to a COA using CybOX.

For example:

```
<coa:Course_Of_Action id="example-1">
  <coa:Title>Block network traffic to 1.2.3.4 on port 4321</coa:Title>
  <coa:Type xsi:type="stixVocabs:CourseOfActionTypeVocab-1.0">Perimeter Blocking</coa:Type>
  <coa:Related_Observables>
    <coa:Related_Observable id="example-2">
      <cybox:Object id="example-3">
        <cybox:Properties xsi:type="SocketAddress:SocketAddressObjectType">
          <SocketAddress:IP_Address category="ipv4-addr">
            <AddressObject:Address_Value condition="Equals">1.2.3.4</AddressObject:Address_Value>
          </SocketAddress:IP_Address>
          <SocketAddress:Port>
            <PortObject:Port_Value condition="Equals">80</PortObject:Port_Value>
          </SocketAddress:Port>
        </cybox:Properties>
      </cybox:Object>
    </coa:Related_Observable>
  </coa:Related_Observables>
</coa:Course_Of_Action>
```

#### Impact
There is no expected compatibility impact. Producers will have the option to use the new fields and consumers can choose to handle them or not as with any other field in STIX.

#### Requested Feedback

1. Should this capability be added to STIX?
1. Is the manner in which it's being added correct?