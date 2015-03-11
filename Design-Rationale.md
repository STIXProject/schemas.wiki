# Design Choices

[See this page for general implementation advice](https://stixproject.github.io/documentation/concepts/)

## Versioning
[see page](https://github.com/STIXProject/schemas/wiki/Design:-Versioning)

## Data Markings
- We use a list of XPaths to mark specific elements, because of TODO

## Language Choice
- We use XML, because TODO

## Implementation
- Rather than storing XML data in a persistent database, we suggest that developers parse STIX data and store it in their a database-specific manner. [Python scripts](https://github.com/STIXProject/python-stix) along with database-specific queries may be used to export STIX content on demand.