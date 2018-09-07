# Welcome to the *R2F* (Right To Be Forgotten spark job) wiki

This wiki has usage and technical information on the R2F spark job.

## Purpose

R2F is a stand-alone spark job that removes rows from the enriched events which contain specific PII identifiers.
It is intended to enable Snowplow users to easily remove data about a specific user, when the data subject has requested it under the "right to be forgotten" rights in GDPR.

From the point of view of a user deploying snowplow, this job falls under the new category of "housekeeping" jobs, which are background tasks, meant to optimise or, in this case, clean up data.

In terms of data protection this implements the right of data subjects to request erasure of their data, as it is specified under Article 17 of the [GDPR][eugdpr].

To find out how to setup and run it please read the [[setup and running|Setup-Guide]] section.

For technical consideration please read the [[Technical documentation|Technical-Documentation]] section.

[eugdpr]: https://www.eugdpr.org/