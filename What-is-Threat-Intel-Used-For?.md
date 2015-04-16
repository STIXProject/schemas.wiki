## Indicator Sharing

Sharing of technical indicators of compromise, such as suspicious IP addresses, file hashes, etc. To be most useful, should include some context for *why* the indicator is malicious, even if just a comment field.

**Usage:** Block/warn on known malicious activity.

## Victim Targeting / Intent

Targeting information by sector, technical details (e.g. Windows systems, web servers, users), or other aspects.

**Usage:** Used to prioritize response/prevention activities as well as determine who to share with.

## Malware / Tools

Actual samples of malware (not just hashes) or tools as well as descriptions of malware and tools. Distinct from malware indicators.

**Usage:** Source of indicators, determine exploit/patch COA

## Threat Actor / Intrusion Set / Campaign

Collection of information about sustained activity or threat actor, including sophistication, capabilities, and intent. Includes much of the information above (i.e. indicators of a threat actor or campaign)

**Usage:** Connects the dots between things like sophistication, targeting, tools, and indicators in order to make prioritization possible and enable targeted response.

## Course of Action

Information about potential responses (reactive or preventative), including exploit/patch info.

**Usage:** To respond. More commonly shared by threat data providers and DHS, less often by peers/ISAC participants.

## Incident

Details of actual incidents on end systems, including links to the above.

**Usage:** Reporting to authorities, regulatory disclosure, etc. Potentially useful for trending to guide investment prioritization?