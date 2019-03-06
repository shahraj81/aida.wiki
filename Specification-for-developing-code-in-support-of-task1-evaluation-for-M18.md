# Introduction

This document describes the implementation details and decisions made for strictly with respect to task1 evaluation.

# Queries and query application

There are two types of queries used for evaluation task1:

1. Class queries
2. Graph queries

This section provides:

  - a brief description of the query types
  - an example queries and their output when applied to an example KB,
  - implementation details of query application.

## Class queries

A class query ask for all mentions of a certain type. Following are some of the important pieces of information that should be kept in mind when writing SPARQL queries, resolve-queries, pooler and scorer:

* SPARQL queries will use a custom function to match the type in the query with all finer-grained subtypes of that type.
* Use IOU (intersection-over-union) when aggregating confidence. Details: TBD 



### Example # 1
TBD

# Pooling

# Scoring

# Update history
March 3rd, 2019:
  - First draft (by Shahzad Rajput)