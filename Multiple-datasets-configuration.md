A given institution implementing a CDM may have more than one datasets in CDM.
A research may want to execute an OHDSI study on multiple CDM datasets and data and result schema should not refer to conflicting table names.

This wiki page documents a configuration that is most common at many implementing institution.

For example, a read-only schema with CDM data (e.g., person table, measurement table) may be in schema `dataA`.
To allow (for example for Achilles) to write to result tables (e.g., achilles_results table), a corresponding schema (with write privileges) would be `data_A_results`.

***

Example setup for multiple datasets:

    data schema,results schema
    ---------------------------
    dataA,dataA_results
    dataB,dataB_results

