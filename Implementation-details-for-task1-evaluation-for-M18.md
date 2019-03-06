# Introduction

This document describes the implementation details and decisions made for task1 evaluation.

# Queries and query application

There are two types of queries used for evaluation task1:

1. Class queries
2. Graph queries

This section provides:

  - a brief description of the query types
  - an example queries and their output when applied to an example KB,
  - implementation details of query application.

## Class queries

### Brief description

Broadly speaking, a class query ask for all mentions of a certain type.

### Example # 1

#### SPARQL query

~~~
# Query: AIDA_CL_2019_1
# Query description: Find all mentions of type PER.MilitaryPersonnel.MilitaryOfficer
SELECT ?doceid ?sid ?kfid ?so ?eo ?ulx ?uly ?lrx ?lry ?st ?et ?cv
WHERE {
		?statement1    a                    rdf:Statement .
		?statement1    rdf:object           ldcOnt:PER.MilitaryPersonnel.MilitaryOfficer .
		?statement1    rdf:predicate        rdf:type .
		?statement1    aida:justifiedBy     ?justification .
		?justification aida:source          ?doceid .
		?justification aida:confidence      ?confidence .
		?confidence    aida:confidenceValue ?cv .
		OPTIONAL { ?justification a                           aida:TextJustification .
				   ?justification aida:startOffset            ?so .
				   ?justification aida:endOffsetInclusive     ?eo }
		OPTIONAL { ?justification a                           aida:ImageJustification .
				   ?justification aida:boundingBox            ?bb  .
				   ?bb            aida:boundingBoxUpperLeftX  ?ulx .
				   ?bb            aida:boundingBoxUpperLeftY  ?uly .
				   ?bb            aida:boundingBoxLowerRightX ?lrx .
				   ?bb            aida:boundingBoxLowerRightY ?lry }
		OPTIONAL { ?justification a                           aida:KeyFrameVideoJustification .
				   ?justification aida:keyFrame               ?kfid .
				   ?justification aida:boundingBox            ?bb  .
				   ?bb            aida:boundingBoxUpperLeftX  ?ulx .
				   ?bb            aida:boundingBoxUpperLeftY  ?uly .
				   ?bb            aida:boundingBoxLowerRightX ?lrx .
				   ?bb            aida:boundingBoxLowerRightY ?lry }
		OPTIONAL { ?justification a                           aida:ShotVideoJustification .
				   ?justification aida:shot                   ?sid }
		OPTIONAL { ?justification a                           aida:AudioJustification .
				   ?justification aida:startTimestamp         ?st .
				   ?justification aida:endTimestamp           ?et }
}
~~~

#### KB

#### Output

# Pooling

# Scoring

# Update history
March 3rd, 2019:
  - First draft (by Shahzad Rajput)