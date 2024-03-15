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
The implementation for MIRAGE consists of two files, present in the code repository. These two files can be inspected in order to understand what data the CGE model needs to provide (by "Make X" in the example, resulting in the contents of X), and how to instruct CAPRI to interpret the data in the proper way. The latter is the actual definition of the interface between the models, and it is done for the case of MIRAGE in mirage.gms.

The interface, as exemplified by mirage.gms, is implemented using GAMS environmental variables (strings) defined by $set and $macro. The $set commands defines the names of the symbols to look for in the GDX file (X), whereas the $macro strings define how to read the MM parameters, essentially the order of indices but also converting the unit to the expected one (e.g. percent). The following table lists the required $set strings, which also is the list of symbols that the CGE model needs to send to CAPRI. The first column shows the name of the string variable in CAPRI, the second briefly explains its meaning, and the third provides the string value in the MIRAGE implementation as example. Note that for the interface to work, the file pointed to in the string %file_MM% (the first line) must contain all the symbols that follow in the remaining rows in the third column of the table.


| $set | Explanation | Example string in link with MIRAGE |
| ---- | ----------- | ---------------------------------- |
| file_MM                | Location of GDX-file with input data from MM (relative or absolute path) | `pol_input\link_cge\results_mirage_ceta_wp1.gdx` |
| par_priceChgMmTrad     | GDX symbol containing producer price changes | `Price_Producer_Change` |
| par_priceChgMmEndw     | GDX symbol containing endowment price changes | `Price_Changes` |
| par_quantMmTrad        | GDX symbol containing production quantities (at constant price, for quality check) | `Prod_Volume` |
| par_quantChgMmTrad     | GDX symbol containing production quantity changes (at constant price, for quality check) | `Prod_Volume_Changes` |
| par_endwShareBaseline  | GDX symbol containing the baseline shares of Endowments in Sectors | `Share_Baseline` |
| set_mmTrad             | Set containing tradable commodities | `sector_mirage` |
| set_mmEndw             | Set containing endowment commodities | `ENDW_COMM_mirage` |
| set_mmReg              | Set containing regions | `Countries_mirage` |
| map_GTAP_to_mmTrad     | Mapping of GTAP to MM tradable sectors | `Map_i` |
| map_GTAP_to_mmEndw     | Mapping of GTAP to MM endowments | `Map_ENDW_COMM` |
| map_GTAP_to_mmReg      | Mapping of GTAP to MM regions | `Map_r` |

The interface also uses instructions regarding how to interpret the symbols. This is needed in case the order of the indices is not the same in both models. The translation is done using the GAMS "$macro" facility, where the string in the macro command is parsed and interpreted as if it were a function, and the arguments re-arranged to match according to the names used in the definition. The list of macros is given in the table below, with examples from the link with Mirage. For instance, in the first line, if we use (in CAPRI) the string m_priceChgMmTrad(mmReg,mmTrad) it will replace that use by the expression "Price_Producer_Change(mmTrad,mmReg)*100", i.e. turning the indices around and multiplying by 100. 

| $macro | Explanation | Example string in link with mirage |
| ------ | ----------- | --------------------------- |
| m_priceChgMmTrad(mmReg,mmTrad)           | Producer price changes (percent) for outputs and inputs | `Price_Producer_Change(mmTrad,mmReg)*100` |
| m_priceChgMmEndw(mmReg,mmEndw,mmTrad)    | Endowment price changes (percent) | `Price_Changes(mmEndw,mmTrad,mmReg)*100` |
| m_quantMmTrad(mmReg,mmTrad)              | Volumes (constant dollar) | `Prod_Volume(mmTrad,mmReg,"2030","sim")` |
| m_quantChgMmTrad(mmReg,mmTrad)           | Volume changes (percent) | `Prod_Volume_Changes(mmTrad,mmReg,"2030","sim")*100` |
| m_endwShareBaseline(mmReg,mmEndw,mmTrad) | Cost shares of each endowment in each sector in the baseline | `Share_Baseline(mmEndw,mmTrad,mmReg)` |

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