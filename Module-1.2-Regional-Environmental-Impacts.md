Introduction
-------------

The module consists of a top-down link from the CGE model to CAPRI. The CGE model determines prices of commodities and endowments and sends them to CAPRI. In CAPRI, those price changes are taken as given, and the sector model is used to compute impacts on regional production and economic and environmental indicators. 

How it is working
-----------------

The module requires changes in both the CGE model and in CAPRI, as illustrated by the following flow chart...


```mermaid
graph TB
    subgraph CGE[CGE model]
      A[Make X]
    end
    subgraph CAPRI[CAPRI model]
      direction TB
      B[Use X]
      C[Report link]
    end
    D[(CAPRI report)]
    A-->X-->B
    C-->D
    CAPRI-->D

```

Implementation of the module for MIRAGE
---------------------------------------
Link to the GAMS file of the repo?

Implementation for another CGE model
------------------------------------
Perform the following steps to implement this link for another CGE model than MIRAGE.

1. Do this
2. Do that
3. Enjoy!
 