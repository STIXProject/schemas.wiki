An open discussion of the requirements and use cases for Indicator Sharing.

**Note: this is an area for discussion, not for ground truth. Please see the documentation on http://stixproject.github.io if you're looking for information on how things are done now. Otherwise, edit away.**

## Preamble / Background
The best way I could find to frame this discussion was in the context of a sharing organization and a sharing organization's membership. For the use cases that are written assume the following:

There is a sharing organization that has multiple members. Sharing organizations might federate information sharing between each other. Recognize that one organization can participate in multiple sharing organizations concurrently, though that is not discussed at this time. For the purpose of this page, a sharing organization is considered a distinct entity whose purpose is to facilitate information sharing. In reality, the described "sharing organization" might represent one function of a larger organization.

Please note that this section is on Indicator _Sharing_, not the Indicator constructs themselves. The implementation of these use cases may cross boundaries between STIX and TAXII.

## Use Cases
1. A Member organization submits an Indicator to the sharing organization for redistribution
1. The sharing organization approves the Indicator - whether by automated or manual means – and redistributes the indicator. (At this point, the sharing organization becomes the “owner” of the indicator, keeping track of all modifications/revisions)
1. The sharing organization rejects the Indicator - whether by automated or manual means - and notifies the original sender.
1. Member org tells a sharing organization that an indicator is rubbish
1. Member org tells a sharing organization that an indicator is good
1. Member org tells a sharing organization that an indicator is no longer valid
1. Member org submits an improved Indicator to the sharing organization
1. Member org sites the indicator (Note - what's the requirement behind this use case?)
1. The Sharing organization sends an update to a previously published indicator.

## Other discussion
Are there any missing use cases?