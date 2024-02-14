![BATModel_logoroundsmall](https://github.com/BATModules/BATModules/blob/main/images/BATModel_logo_round_small.png)
# Link CAPRI to a CGE
*By Torbjörn Jansson, Swedish University of Agricultural Sciences, Uppsala, Sweden*

[Motivation](#Motivation) | [How it is working](#How-it-is-working) | [Implementation of the interface for a CGE model](#Implementation-of-the-interface-for-a-CGE-model)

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

# Implementation of the interface for a CGE model
The implementation for MIRAGE consists of two files, present in the code repository. These two files can be inspected in order to understand what data the CGE model needs to provide (by ???.gms in the example, resulting in the contents of X), and how to instruct CAPRI to interpret the data in the proper way. The latter is the actual definition of the interface between the models, and it is done for the case of MIRAGE in mirage.gms.

The interface, as exemplified by mirage.gms, is implemented using GAMS environmental variables (strings) defined by $set and $macro. The $set commands defines the names of the symbols to look for in the GDX file (X), whereas the $macro strings define how to read the MM parameters, essentially the order of indices but also converting the unit to the expected one (e.g. percent). The following table lists the required symbols, briefly explains their meaning, and provides an example for the MIRAGE implementation.


| Type | Name | Example from link with MIRAGE | Explanation |
| ---- | ---- | ----------------------------- | ----------- |
| $set | file_MM | pol_input\link_cge\results_mirage_ceta_wp1.gdx | Location of GDX-file with input data from MM (relative or absolute path) |
| $set | par_priceChgMmTrad | Price_Producer_Change | GDX symbol containing producer price changes |
| $set | par_priceChgMmEndw     | Price_Changes | GDX symbol containing endowment price changes |
| $set | par_quantMmTrad        | Prod_Volume | GDX symbol containing production quantities (at constant price, for quality check) |
| $set | par_quantChgMmTrad     | Prod_Volume_Changes | GDX symbol containing production quantity changes (at constant price, for quality check) |
| $set | par_endwShareBaseline  | Share_Baseline | GDX symbol containing the baseline shares of Endowments in Sectors |
| $set | set_mmTrad             | sector_mirage | Set containing tradable commodities |
| $set | set_mmEndw             | ENDW_COMM_mirage | Set containing endowment commodities |
| $set | set_mmReg              | Countries_mirage | Set containing regions |
| $set | map_GTAP_to_mmTrad     | Map_i | Mapping of GTAP to MM tradable sectors |
| $set | map_GTAP_to_mmEndw     | Map_ENDW_COMM | Mapping of GTAP to MM endowments |
| $set | map_GTAP_to_mmReg      | Map_r | Mapping of GTAP to MM regions |
| $macro | m_priceChgMmTrad(mmReg,mmTrad)           | Price_Producer_Change(mmTrad,mmReg)*100 | Producer price changes (percent) for outputs and inputs  |
| $macro | m_priceChgMmEndw(mmReg,mmEndw,mmTrad)    | Price_Changes(mmEndw,mmTrad,mmReg)*100 | Endowment price changes (percent) |
| $macro | m_quantMmTrad(mmReg,mmTrad)              | Prod_Volume(mmTrad,mmReg,"2030","sim") | Volumes (constant dollar) |
| $macro | m_quantChgMmTrad(mmReg,mmTrad)           | Prod_Volume_Changes(mmTrad,mmReg,"2030","sim")*100 | Volume changes (percent) |
| $macro | m_endwShareBaseline(mmReg,mmEndw,mmTrad) | Share_Baseline(mmEndw,mmTrad,mmReg) | Cost shares of each endowment in each sector in the baseline |

Finally, the interface file must contain some instructions to CAPRI about which reference policy scenario to use in the simulation, where any auxiliary reporting file to use is located, and finally execute the logic that converts all the settings done above to a shock for CAPRI. That is done by the following sequence of statements:

`*--------------------------------------------------------------------------------------------------`

`* --- Specify the baseline scenario to which the supply models should have been calibrated`

`*--------------------------------------------------------------------------------------------------`

`$set baselineScenario "cap_after_2014\ref.gms"`

`$setGlobal baselineScenario_underscores "res_2_%BAS%%SIM%cap_after_2014_ref%reg_agg%"`

`*--------------------------------------------------------------------------------------------------`

`* --- Specify a custom reporting file to be used in this scenario`

`*--------------------------------------------------------------------------------------------------`

`$setGlobal customReport "pol_input\link_cge\report.gms"`

`*--------------------------------------------------------------------------------------------------`

`* --- Include the logic of the link`

`*--------------------------------------------------------------------------------------------------`

`$include "pol_input\link_cge\logic.gms"`

![BATModel_EUAcknowledgement](https://github.com/BATModules/BATModules/blob/main/images/BATModel_EUAcknowledgement_bottom.png)