# Welcome to the **Right To Be Forgotten** (R2F) wiki

This wiki has usage and technical information on the R2F job

## Purpose

The purpose of the R2F job is to remove data pertaining to an individual that can be uniquely identified in the enriched events
 archive using one single value in a field (e.g. user_id).

It is implemented as a spark job and the current implementation is based on some important assumptions, which are: 

1. The entire list of values, is small enough to fit in memory of every node