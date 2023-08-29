![BATModel_logoroundsmall](https://github.com/BATModules/BATModules/blob/main/images/BATModel_logo_round_small.png)
# Link CAPRI to a CGE
*By Torbjörn Jansson, Swedish University of Agricultural Sciences, Uppsala, Sweden*

[Motivation](#Motivation) | [How it is working](#How-it-is-working) | [Implementation of the module for MIRAGE](#Implementation-of-the-module-for-MIRAGE) | [Implementation for another CGE model](#Implementation-for-another-CGE-model)

## Motivation

CAPRI has the capacity to compute environmental impact indicators on a regional (NUTS2) level in the EU and some associated countries. This makes the model attractive to use to "downscale" the results of more aggregated CGE models and to use CAPRI to derive regional environmental impacts. This module provides a top-down link from a GTAP-based CGE model to CAPRI. The quality of such a link is strongly depending on the similarity of the data of the two models, in particular the cost shares of the various sectors. To understand why this is important, consider the case where a resource, say chemical inputs like fertilizers, is a large share in one model, and a small share in the other. A price change will then have a large impact in one of the model and a small impact in the other. In many cases, given that price changes of inputs and outputs interact, the two models can even react in with different signs for the same sector. To be able to detect such cases, the module also provides and a "trafic-light" indicator that describes similarities between outcomes on a green-red scale.

## How it is working

The flow chart below illustrates the principles of the module. Starting from the top, the CGE model determines prices of commodities and endowments, called "X" in the figure. This part must be programmed in the CGE model, and an example of implementation for MIRAGE is included in the code repository here. In CAPRI, the price changes in X are taken as given, and used to compute a shock in CAPRI, using standard CAPRI shock mechanisms. The code for doing that conversion is available in "file something" in the code base. The sector model is used to compute impacts on regional production and economic and environmental indicators. 

In addition to the key link mechanisms, the module contains an auxiliary reporting file for CAPRI that uses both X and the outputs of CAPRI itself to compute a "trafic light" index showing the similarity between overlapping model outcomes such as production quantities in the CGE model and CAPRI.


```mermaid
graph TB
    subgraph CGE[CGE model]
      A[Make X]
    end
    subgraph CAPRI[CAPRI model]
      direction TB
      B[Use X]
      C[Report link]
      T[Excel template]
    end
    D[(CAPRI report)]
    A-->X-->B
    C-->D
    T-->C
    CAPRI-->D

```

## Implementation of the module for MIRAGE
The implementation for MIRAGE consists of two files, present in the code repository.

| File | Description |
| ---- | ----------- |
| mirage.gms | This is the policy file used in CAPRI, and it uses global variables and macros to define how the symbols of X are to be interpreted|
| ???.gms | This is the logic to include in MIRAGE that generates X for CAPRI |

## Implementation for another CGE model
Perform the following steps to implement this link for another CGE model than MIRAGE.

1. Do this
2. Do that
3. Enjoy!
 