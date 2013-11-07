**Status**: Unreleased  
**Comment Period Closes**: TBD  
**Affects Backwards Compatibility**: NO  
**Relevant Issue**: https://github.com/STIXProject/schemas/issues/67

#### Background Information
The course of action type vocabulary is used within the ```Type``` field of the ```Course_Of_Action``` component to allow producers to describe the type of the course of action they are representing. This field is present in STIX 1.0.1 and is a controlled vocabulary type however no vocabulary has been defined.

#### Proposal

We should develop a vocabulary for representing types of courses of action. That vocabulary will become the default for the ```Course_Of_Action/Type``` field.

A community member suggested the following list:

* Blocking
* Black-listing
* Redirecting
* Hardening
* Patching
* Eradicating
* Rebuilding
* Training
* Monitoring
* Honey Pot
* Physical Access Restrictions
* Logical Access Restrictions
* Public Disclosure
* Diplomatic
* Policy
* ECS
* Other

The created vocabulary will be added to the ```stix_default_vocabularies.xsd``` file using the same structure as existing vocabularies and the schema annotations for the ```Course_Of_Action/Type``` field will be updated to suggest the new vocabulary as the default.

#### Impact
There is no compatibility impact expected to this change. Producers can use the new vocabulary as they choose and consumers can accept it or continue to accept free-form text as before.

#### Requested Feedback

1. Do all of the items being suggested for inclusion make sense? Are the names accurate?
1. We'll need to add descriptions to these names. Are there any suggestions for descriptions?