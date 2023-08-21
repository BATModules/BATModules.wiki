![BATModel_logoroundsmall](https://github.com/BATModules/BATModules/blob/main/images/BATModel_logo_round_small.png)

# Material flows and footprints

*Modular enhancement of trade analysis with simulation models in GAMS or GEMPACK developed by Marijke Kuiper (Wageningen Economic Research)*

[Objective](#objective)
[ |  Applicability & incompatibilities](#applicability--incompatibilities)
[ |  Link to target model](#link-to-target-model)
[ |  Module description](#module-description)
[ |  GEMPACK implementation](#gempack-implementation)

[Links between module and target model](#figure-link-of-module-to-target-model) 
[ |  Link quantity coefficients and model variables](#table-link-between-the-new-quantity-coefficients-and-standard-gtap-v7-variables)

## Objective

Driven by the SDGs and climate agreements economic models are increasingly used for integrated assessments where biophysical impacts (like GHG emission, land use) are assessed alongside economic indicators. Especially when linking an economic model to a biophysical model it is important to be clear on the extent to which the monetary-based estimates satisfy material balance constraints. This module derives consistent regionalized material balances from a standard GTAP v7 style database by stripping taxes and margins from commodity flows. From these material balances the Leontief Inverse matrix is derived which traces produced commodities to final demand through global value chains. Combining the tracing with production characteristics like physical production levels, land use etc. multi-dimensional footprints of final demand can be computed. These footprint measures allow forward looking life-cycle (LCA) assessments.

## Applicability & incompatibilities

The code has been structured to work with standard GTAP v7 databases. It consists of three parts: 
1.	*Database adjustment*: addition of quantity estimates for the material balances to the model database
2.	*Model extension*: add-on code to update the new data with quantity changes from the model
3.	*Post-simulation calculations*: check the consistency of material flows, calculation of the Leontief inverse, derivation of footprint estimates based in the direct and indirect flows of commodities.

The additions have no impact on model results, variables standard in the GTAP v7 model are used to update the quantity estimates. The current code use GEMPACK to invert the Leontief. For large models this inversion may take excessive time or even fail. R code is being prepared as an alternative for the post-simulation calculations as it is better able to handle inversion of large databases. 


## Link to target model
The table below lists how the new quantity coefficients are linked to standard GTAP (using v7 notation) variables in the target model. The figure summarizing the interactions between the target model and the module shows that the module extends the model database, gets updated and is then used in post-simulation calculations of material balances and footprints. There is thus no feedback to the target model, model results are thus not influenced by the addition of this module. 
 
   
 #### *Table: Link between the new quantity coefficients and standard GTAP v7 variables*

| Coefficient       | Variable        | Variable description                                            |
|------------------|------------------|------------------------------------|
| MBL_PROD_q(c,a,r)     | qca(c,a,r)      | Supply of commodity *c* by activity a in r                      |
| MBL_d_INT_q(c,a,r)    | qfd(c,a,r)      | Demand for domestic commodity c by activity a in region r       |
| MBL_m_INT_q(c,a,d)    | qfm(c,a,d)      | Imported commodity c for use by activity a in region r          |
| MBL_d_FINP_q(c,r)     | qpd(c,r)        | Private household demand for domestic commodity c in region r   |
| MBL_m_FINP_q(c,d)     | qpm(c,d)        | Private household demand for imported commodity c in region *d* |
| MBL_d_FING_q(c,r)     | qgd(c,r)        | Government demand for domestic commodity c in region r          |
| MBL_m_FING_q(c,d)     | qgm(c,d)        | Government demand for imported commodity c in region d          |
| MBL_d_FINI_q(c,r)     | qid(c,r)        | Investment demand for domestic commodity c in region r          |
| MBL_m_FINI_q(c,d)     | qim(c,d)        | Investment demand for imported commodity c in region r          |
| MBL_TRADE_q(c,r,d)    | qxs(c,r,d)      | Export sales of commodity c from source r to destination d      |
| MBL_TRANSS_q(m,r)     | qst(m,r)        | Supply of margin m from region r for international transport    |
| MBL_TRANSD_q(m,c,r,d) | qtmfsd(m,c,r,d) | International usage margin m on c from r to d                   |

 

```mermaid
classDiagram

  ExtendedDatabase <|-- DataModule 
  TargetModel <|--  ExtendedDatabase
  UpdatedDatabase <|-- TargetModel
  PostSimModule <|-- UpdatedDatabase

  ExtendedDatabase: Addition of quantity estimates by removing taxes and transport margins
  ExtendedDatabase: New coefficients as listed in table above 

  UpdatedDatabase: Update quantities using target model variables
  UpdatedDatabase: Link between new coefficient and model variables as listed in table above

  TargetModel: Models using GTAP data and providing changes in quantities
  DataModule: MBL - database additions
  PostSimModule: MBL - Post-simulation material balances & footprints
```
 #### *Figure: Link of module to target model*

## Module description
This section describes (1) how the module extends existing modelling approaches and the literature it builds upon; (2) a mathematical description of the adjustment process; (3) data and parameters needs with potential sources; (4) benchmarking considerations. This text draws heavily on Kuiper, M  et al. (in preparation).

### Motivation and context
An extensive literature on the direct and indirect global linkages between consumption and production builds on global multi-region input-output tables (MRIO) rooted in life cycle analysis. Combining MRIO with satellite accounts of indicators of interest, for example GHG emissions linked to fossil fuel use,  allows calculation of direct and indirect impacts of consumption. Derived from MRIO’s technical coefficients the Leontief inverse provides direct and indirect amounts of commodities needed to produce one unit of final product. Combined with a GHG satellite account this provides the GHG footprint (see for example the method description in Lenzen et al. 2022). The combination of MRIO with satellite accounts has been used to trace a wide variety of social and environmental spillovers. Examples are material footprints (Lenzen et al. 2022); forced labour, work accidents and emissions embodied in fossils and minerals (Malik et al. 2022); emissions, employment and income in food (Malik et al. 2021), inequality (Alsamawi et al. 2014); and corruption (Xiao et al. 2018). A review of environmental and social footprints of international trade by Wiedmann and Lenzen (2018) shows that negative impacts of consumption in high income regions tend to get outsourced to lower income regions via international trade.

While providing important insights in historical patterns this footprint literature is less suitable for ex-ante policy analysis. There is a large appeal of footprints in the policy debate on equality, showing for example that the richest 10%  of the world is responsible for 52% of emissions from 1990-2015 while the poorest 50% are responsible for only 7% (Gore 2020). But as these historical MRIO studies do not include behavioural responses they can be misleading if used for ex-ante policy assessments (Rutherford 2010). If, for example, a carbon tax would be imposed in rich regions to address the historic carbon inequality both producers and consumers will alter their decisions, affecting both input use (and thus technical coefficients) as well as composition of final demand. The carbon tax is thus likely to be much less effective, and may even become counterproductive, than a MRIO based analysis on historical data would suggest.
Multiregional general equilibrium (CGE) models start from the same type of data as used in global MRIO studies, but by adding behavioural responses CGEs are suitable for ex-ante policy assessments. These responses include changes in producer and consumer decision but may also include changes in environmental conditions when linking GHG emissions to yield changes (Van Der Mensbrugghe 2010). Using CGE models stand-alone or in combinations with other models allows for ex-ante integrated assessments for example on progress towards SDGs (Philippidis et al. 2020), land use as a key driver of environmental impact (Stehfest et al. 2019), or on climate mitigation and food security (Fujimori et al. 2019).

From CGE models counterfactual MRIO databases can be constructed allowing ex-ante footprint studies while accounting for behavioural responses to the simulated policies (or other drivers like population growth). Examples are the calculation of nutritional content (Britz 2022) and tracing of value-added (Antimiani, Fusacchia, and Salvatici 2018). Philippidis et al. (2021) trace water, land and GHG emissions linked to diet change in a global CGE model but do not use a Leontief inverse but a less precise within-model approximation limited to food commodities. To our knowledge these existing GTAP-based approaches use monetary values including taxes and transport margins as their proxy for the quantities which may give imports flows undue weight compared to domestic flows. In addition our approach includes an explicit check on material balances, scaling flows where needed to use consistent numbers in the Leontief Inverse calculations. 

### Deriving quantities from a GTAP database

The GTAP database describes the global economy through expenditures which do not provide insight in the underlying prices and quantities. Common practice is to set initial prices at 1 which sets initial quantities equal to the total expenditure. With this assumption one can derive material balances from the GTAP database tracing production from producing regions *r* to its uses as intermediate input, final demand or transport services in destination regions *d*. The regionalized material balances are akin to MRIO analyses combining production, intermediate and final demand from multiple regions into a single table. As we are concerned with tracing material flows, however, we cannot take expenditure values from the GTAP database as is. We need to adjust several values to assure initial balancing in quantity terms and avoid inclusion of import duties and transport margins that may give undue additional weight to import flows.

The sections below describe the adjustments. The accompanying Excel file contains a SAM based representation of the data for the ROW region from a highly aggregated MAGNET database used to illustrate our code. Such a SAM format makes it easier to see the adjustments needed than the standard GTAP database format. We use the following common set notations: *c* = commodities (COMM), *a* = activities (ACTS), *r* = producing regions (REG), d = destination regions (REG), *m* = margins (MARG).

#### Adjusting domestic purchases at basic prices for production taxes

One may assume that given the balanced nature of the GTAP database the supply of commodities by activities equals the demand for domestic intermediate and final use plus exports. Deriving this first material balance from the ROW example in the Excel file shows a substantial gap for all commodities. The columns for domestic supply (d_COMM columns in the SAM) shows the origin of the gap, the inclusion of production taxes and export subsidies in the value of domestic commodities at basic prices. Using the supply and demand numbers as is would thus provide an inconsistent tracing, starting with a material imbalance. It would also give too much (in case of export taxes) or too little (export subsidies) weight to exports when tracing the distribution of output to destinations. This tracing is not sensitive to the level of output, but it is sensitive to the shares of each destination in total output.

The connection between the production at basic prices (MAKES(*c,a,r*)) and demand categories is given by:

*production* = *domestic intermediate demand* + *domestic final demand* + *exports to global transport pool (for margin commodities)* + *exports* + *production tax* + *export taxes*

Formulated in GTAP database coefficients and using {} to group the different categories:

∑*a* MAKES(*c,a,r*) = ∑*a* VDFB(*c,a,r*) + {VDPB(*c,r*) + VDGB(*c,r*) + VDIB(*c,r*) + ∑*d* VFOB(*c,r,d*) + VST(*m,r*) } - { ∑*a* MAKEB(*c,a,r*) - ∑*a* MAKES(*c,a,r*) } - { ∑*d* VFOB(*c,r,d*) - ∑*d* VXSB(*c,r,d*) } [1}

The direct production taxes (MAKEB(*c,a,r*) - MAKES(*c,a,r*) and export taxes (VFOB(*c,r,d*) - VXSB(*c,r,d*)) account for the difference between demand at basic prices for intermediate demand (VDFB(*c,a,s*)), final demand (private VDPB(*c,s*), government VDGB(*c,s*), investment VDIB(*c,s*)), exports of margin commodities (*m*) to the global pool (VST(*m,s*) ) and f.o.b. commodity exports to destination regions *d (*VFOB(*c,r,d*)).

Deducting exports taxes implies initializing exports at basic prices (VXSB(*c,r,d*)). Equation 1 also shows that the demand categories add up to ∑*a* MAKEB(*c,a,r*). To exclude the production taxes we thus divide the demand by the production tax rate (∑*a* MAKEB(*c,a,r*) / ∑*a* MAKES(*c,a,r*)), getting a balanced material flow equation in terms of the supply before production taxes:

PROD_q(*c,r*) = ∑*a* d_INT_q(*c,a,r*) + d_FINP(*c,r*) + d_FING(*c,r*) + d_FINI(*c,r*) + ∑*d* TRADE_q(*c,r,d*) + TRANSS_q(*m,r*) [2]

where PROD_q(c,r) is the quantity porduced of commodity c in r, computed as ∑*a* MAKES(*c,a,r*).

#### Adjusting import purchases at basic prices for trade taxes and trade margins

Quantities of non-margin exports from region *r* to region *d* (TRADE_q(*c,r,d*)) end up in intermediate and final import demand in region *d*. As regional sourcing of trade is not explicit in these purchases their values at basic prices include international transport costs and import duties. This is visible in the SAM in the import column where origin-specific values of transport margins (trans_REG) and import taxes (tmm_REG) are added to the FOB value of imports. We can correct for these in our material flow calculations by computing the share of each import demand category in total imports. Using basic prices in this calculation avoids the import sales taxes (tssm\_) that each intermediate and final demand categories may need to pay as well. We first compute total demand for imports at basic prices (MTOTB(*c,d*)):

MTOTB(*c,d*) = ∑*a* VMFB(*c,a,d*) + VMPB(*c,d*) + VMGB(*c,d*) + VMIB(*c,d*) [3]

computed from intermediate (VMFB(*c,a,d*)), private household (VMPB(*c,r*)), government (VMGB(*c,r*)) and investment (VMIB(*c,r*)) demand at basic prices. We can then compute quantities of imports demanded from source region r in destination region *d* for each of the demand categories using the shares in import demand and the quantities of trade:

m_INT_q(*c,a,d*) = ∑*r* [VMFB(*c,a,d*) / MTOTB(*c,d*) ] \* TRADE_q(*c,r,d*) [4a]

m_FINP_q(*c,d*) = ∑r [VMPB(*c,d*) / MTOTB(*c,d*) ] \* TRADE_q(*c,r,d*) [4b]

m_FING_q(*c,d*) = ∑r [VMGB(*c,d*) / MTOTB(*c,d*) ] \* TRADE_q(*c,r,d*) [4c]

m_FINI_q(*c,d*) = ∑*r* [VMIB(*c,d*) / MTOTB(*c,d*) ] \* TRADE_q(*c,r,d*) [4d]

Note that while we need to make the link to bilateral trade to derive the quantities we sum over all source regions *r* to get a coefficient that matches the variables used in the standard GTAP model.

#### Adjusting demand for transport margins

Transport margins on international trade are modeled through the use of a global transport pool in the GTAP database. This global transport pool is not explicit in the Excel file but can be computed from summing regional supply (VST(*m,t*)) and demand (VTMFSD(*m,c,r,d*)) for international margin commodities. When correcting for output taxes we reduced the value of the supply to the global pool (VST(m,r)) to get quantities supplied to the global pool (TRANSS_q(*m,r*)). To balance the global pool we also need to reduce the quantity of demandend transport services (TRANSD_q(*m,c,r,d*). Lacking data on bilateral flows of transport margins we adjust all demand with the rate at which total supply of transport services is reduced:

TRANSD_q(*m,c,r,d*) = ∑*t* TRANSS_q(*m,t*) / ∑*t* VST(*m,t*) \* VTMFSD(*m,c,r,d*) [5]

where VTMFSD(*m,c,r,d*) is the value of demand for transport margins *m* from the global pool for imports of *c* in region *d* from region *r*.

#### Why activity taxes nor endowments need to be removed

With a focus on getting as close to material flows as possible one may consider removing activity taxes and possible other entries like value-added from the estimated quantity output. The activity columns in the SAM indicate that these can be a considerable component of the total activity value captured by ∑*c* MAKES(*c,a,r*). Such adjustments, however, would scale supply and demand sides of our material balance equation with the same factor. In contrast to the adjustments described above it would not affect the alllocation of output between different demand categories.

This links to a remaining limitation of our approach in that our expenditure-based quantity estimates are in a sense arbitrary. We are unable to pick up price differences across commodities in our source database. We thus cannot capture that identical total expenditures may imply very different quantity estimates if commodity prices are radically different. With the material tracing over destinations being affected by their shares of in total output but not the level of the output, this limitation does not affect the footprint calculations for which we derive these dollar-based quantities.

For some commodities, like primary production, physical quantities can be obtained and could be used in our initialization. It would amount to applying a scaling factor to the dollar based quantity estimates derived above. As this complicates the model database adjustments but does not affect the material balance tracing we do not include this in our initial quantity calculations, nor in the updating of these quantities in the model. Connections with physical quantities are left for the post-simulation footprint calculations, where a myriad of non-monetary measures can be connected to our material flow tracing.

### Linking quantities to model variables

Quantities are initialized such that they match standard GTAP v7 model variables. Getting updated quantities requires addition of code to a model linking the additions to the database to model variables. The table above matches the quantity coefficients to standard GTAP v7 model variables. The associate code uses standard update statements to provide quantities in the updated basedata file. The model code does not create any feedback from the updated quantity coefficients to the rest of the model, the module thus does not affect model results. 


##3 Regionalized material balances

Using our quantity coefficients we derive regionalized material balances. These first of all provide a check on the consistency of the data, especially relevant for updated quantities from model simulations. CGE models generally operate using value-based CES functions that satisf accounting equations in dollar value terms but may violate physical balances. {tod: add refe to CRESH literature etc.]. Their second purpose is to prepare data in such that we can derive the Leontief inverse describing all direct and indirect flows along global supply chains.

#### Splitting inputs to deal with joint production

The GTAP v7 model allows joint production by splitting production activities (ACT) from commodities produced (COMM). The MAKE matrices linking activities to commodities are thus not square when by-products are present. To compute the Leontief inverse we need a square matrix, else the flow of intermediate inputs to produced output is ambiguous. We thus need to split the activity account of sectors with joint production.

The allocation of inputs over outputs affects the allocation of impacts over products. While from an economists perspective allocations based on value shares are an obvious choice, alternative allocations for example based on weight or assigning all flows to the main product are possible as well. In fact the allocation of materials and thus impacts over joint products is a key component of life cycle analyses as it has far reaching impacts on results. The code initializes activity shares by product (COMM_SHR(*c,i,a,r*)) based on values computed from MAKEB(c,a,r), which can be replaced by shares read from file if these are provided.

COMM_SHR(*c,i,a,r*) = MAKEB(*c,a,d*) / ∑*c* MAKEB(*c,a,d*)

This provides full flexibility allocating flows across joint products without requiring additional data if not available or required.

#### Balances for non-margin demand

We can then construct regionalized material balances where we use *p* for the producing region, *s* for the source region and *d* for the destination region. These three regional dimensions are needed to trace the demand for commodities through processed commodities. So for example we trace demand for wheat produced in region *p*, by the private household in destination region *d* through consumption of processed food (like bread) purchases in region *s.*

Production quantities updated in the model are defined at activity level and need to be summed to define production of commodity *i* in region *s:*

Q_q(*i,s*) =∑*a* PROD_q(*i,a,s*)

Import demand for intermediate use and final demand is not source-region specific and hence allocated again proportionally from bilteral tradeded quantities based on the shares in total imports of commodity *i* (m_TOT_q(*i,d*)):

m_TOT_q(*i,d*) = ∑*a* m_INT_q(*i,a,d*) + m_FINP_q(*i,d) +* m_FING_q(*i,d) +* m_FINI_q(*i,d)*

We compute the shares based on this total to handle any possible divergences between the import demands and the total traded quantities that can be computed from TRADE_q(*i,s,d*). While in theory these should match there are various reasons why this may not hold in updated databases, discussed below. Using the total above assures that the computed shares add to 1 and allowing a conisstent allocation of traded quantities to demand categories.

Using this proportionality assumption we can add the source region to the import demand quantities:

I_q(*i,s,c,d*) = TRADE_q(*i,s,d*) \* [∑*a* COMM_SHR(*c,i,a,d*) \* m_INT_q(*i,a,d*) ] / m_TOT_q(*i,d*),

FP_q(*i,s,d*) = TRADE_q(*i,s,d*) \* m_FINP_q(*i,d) /* m_TOT_q(*i,d*)*,*

FG_q(*i,s,d*) = TRADE_q(*i,s,d*) \* m_FING_q(*i,d)/* m_TOT_q(*i,d*)*,*

FI_q(*i,s,d*) = TRADE_q(*i,s,d*) \* m_FINI_q(*i,d)/* m_TOT_q(*i,d*),

where I_q(*i,c,s,d*) is the demand for the intermediate input *i* from s by commodity *c in d,* FP_q*(i,s,d*) is final demand by the private household for commodity *i*, FG_q(*i,s,d*) government demand and FI_q(*i,s,d*) investment demand.

We can then add the domestic demand. Note that we allow for self-trade by adding domestic demand to import demand from the own region.

I_q(*i,d,c,d*) = I_q(*i,d,c,d*) + ∑*a* COMM_SHR(*c,i,a,d*) \* d_INT_q(*i,a,d*),

FP_q(*i,d,d*) = FP_q(*i,d,d*) + d_FINP_q(i,d)*,*

FG_q(*i,d,d*) = FG_q(*i,d,d*) + d_FING_q(i,d) *,*

FI_q(*i,d,d*) = FI_q(*i,d,d*) + d_FINI_q(i,d).

#### Allocate international margins to demand

When initializing and dupdating quantities we kept international margins traded through the global transport pool separate from the direct demand for commodities including transport. To establish the material balances and provide a full tracing of material flows we need to assign these international margins to intermediate and final demand. Lacking better data we use the regional shares in supply to the global pool to allocate the international transport to destination countries. Using coefficients already defined above we can then compute demand for transport margins *m* from transporting region *t* by demand category in region *d.*

Demand for transport margins *m* from *t* by intermediate demand by commodity *c* in *d* (m_I_TRNS(*m,t,c,d*)) is then computed as:

m_I_TRNS(*m,t,c,d*) = ∑*i* ∑*s* [ TRANSS_q(*m,t*) / ∑*t* TRANSS_q(*m,t*) ] \* [ ∑*a* COMM_SHR(*c,i,a,d*) \* m_INT_q(*i,a,d*) ] / m_TOT_q(*i,d*) ] \* TRANSD_q(*m,i,s,d*)

where the first term between brackets computes the share of transporting region *t* in the total global pool, and the second term computes the share of commodity c in total imports of i. Multiplying both shares by the demand for transport margins for imports *i* from *s* in *d* TRANSD_q(*m,i,s,d*) and summing over i and s provides the total demand for transport margins from *t* linked to intermediate imports by commodity *c* in *d*.

Similarly we can compute the demand for international margins *m* from transporting region *t* from final demand (m_FP_TRNS(*m,t,d*)), government demand (m_FG_TRNS(*m,t,d*)) and investment demand (m_FI_TRNS(*m,t,d*)) :

m_F#\_TRNS(*m,t,d*) = ∑*i* ∑*s* [ TRANSS_q(*m,t*) / ∑*t* TRANSS_q(*m,t*) ] \* [m_FIN#\_q(*i,a,d*) ] / m_TOT_q(*i,d*) ] \* TRANSD_q(*m,i,s,d*)

where \# denotes P, G or I.

We then add the indirect demand for margins *m* from *s* through the global transport pool to direct demand in *d* computed from the regular commodity calculations above:

I_q(*m,s,c,d*) = I_q(*m,s,c,d*) + m_I_TRNS(*m,t,c,d*),

F#\_q(*m,s,d*) = F#\_q(*m,s,d*) + m_F#\_TRNS(*m,t,d*)

where \# denotes P (private household demand), G (government demand) or I (investment demand).

By summing over the imported commodity and source region we lose information on the connection between transport services and specific import flows. If this information is needed, for example to compute the energy footprint linked to imported commodities, these can be retrieved again after the Leontief inverse calculation. Using the share of imported commodities included directly or indirectly in final demand categories and the data on margins by import flow TRANSD_q(*m,i,s,d*) and supply to the global pool TRANSS_q(*m,t*) the transport demand can be split again.

#### Slacks on material balances and scaling of demand

Having defined all components of the material balances we can now check if production equals demand, i.e. whether our quantity estimates provide a consistent picture of material flows through the global supply chains.

We first compute total demand for commodity *i* produced in s:

TOTDEM_q(*i,s*) = ∑*d* [ ∑*c* I_q(*i,s,c,d*) + FP_q(*i,s,d*)+ FG_q(*i,s,d*) *+* FI_q(*i,s,d*)]

As the amounts produced vary widely across commodities we then express the imbalance or slack on the material balance of commodity *i* produced by region *s* (SLACK(*i,p*)) in percentage terms:

SLACK(*i,s*) = 100 \* [TOTDEM(*i,s*) / Q_q(*i,s*) -1]

where the term in brackets is the difference between production and the sum over all region specific destinations. Ideally the slack on the material balances would be zero. Especially with data from simulations there may be imbalances due to non-quantity preserving value-based CES and CET functions in most CGE models.

For consistency of material flow tracing using the Leontief inverse the material balances should hold. As for production there is at most one CET function (in case of joint production) we maintain the production quantity and scale demand categories accordingly:

s_I_q(*i,s,c,d*) = [Q_q(i,s) / TOTDEM(*i,s*)] \* I_q(*i,s,c,d*)

s_F#\_q(*i,s,d*) = [Q_q(i,s) / TOTDEM(*i,s*)] \* F#\_q(*i,s,d*)

where the s\_ denotes that the demand category has been scaled and \# refers to P, G and I demand categories.

### Technical coefficients and deriving the Leontief inverse

The regionalized material balances provide a description of the direct flows from producers to intermediate demand and final demand:

Q_q(i,s) = ∑*c* ∑*d* I_q(*i,s,c,d)* + FD_q(*i,s*)

where FD_q(*i,s*) is total final demand (private household, government and investment) from all regions *d*. Defining input-ouput or technical coefficients T(*i,s,c,d*) by I_q(*i,s,c,d)*/Q_q(c,d) we can rewrite this as

Q_q(i,s) = ∑*c* ∑*d* T(*i,s,c,d)* \* Q_q(c,d) + F_q(*i,d*) where T(*i,s,c,d*) = I_q(*i,s,c,d)* / Q_q(*c,d*).

In matrix notation:

**q** = **Tq** + **f.**

Solving for **q** provides

**q** = (**I**-**T**)\^-1 **f** or **q** = **L** **f,**

where **I** is the identity matrix and **L** is the Leontief inverse matrix ((LI). The LI describes the direct and indirect production of commodities needed to supply final demand **f**.

If the matrix is not too large GEMPACK can be used for matrix inversions. It does require a two dimensional matrix, which we create by combining commodity and regional sets (i.e. pulling i and s together for the rows and c and d for the columns in the input-output matrix). The resulting square matrix IO(*is,cd)* describes the amount of commodity *i* from *s* required to produce one unit of commodity *c* in *d*.

We adapt standard GEMPACK code for matrix inversion available from COPS ( <https://www.copsmodels.com/gp-inv2.htm>) to our variable naming to compute the LI (MBL\_. Note that the inversion may fail without an error message if the matrix is nearly singular. A check on the inversion is thus added which should be (close to) the identity matrix. Using an assertion on the maximum deviation (initialized at 0.001 in the input file) will induce an error.

The LI is also derived for our small example database in the Excel file to illustrate the calculations (worksheet Material balance & Leontief Inv).

### Deriving footprint indicators from the Leontief Inverse

As also illustrated in the Excel file multiplying the LI with final demand quantifies the channels through which commodities end up in final consumption. This distribution also provides a check on avoiding double counting or missing destinations as the sum over all final demand commodities all should add up to total production (see range c95:w110 in the Excel). In the process of deriving the LI we, however, lost the location of the final consumption which may differ from the location of the production of the consumed good appearing in the Excel. This is handled in the footprint calculation code.

To ease the footprint calculations we combine the final demand categories by creating a set *f* of private households, government and investment. We can then derive where the quantities produced end up in final demand by multiplying the LI with the final demand:

Q2FD(*i,p,c,s,#,d*) = LI(*i,p,c,s*) \* s_F#\_q(*c,s,d*)

where \# matches the final demand elements from set *f* to demanded quantities by category P, G and I). LI(*i,p,c,s*) is the Leontief inverse describing the contents of produced commodities I from *p* in consumed commodities *c* from *s*.

Matrix inversion is less precise than solving systems of equations. Hence there can be an imbalance between the sum over the flows of production to final demand Q2FD(*i,p,c,s,d,f*) and production(Q_q(*i,s*)). We allocate any differences that may arise by using the shares of each final demand category in our footprint calculations:

FD_shr(*i,p,c,s,f,d*) = Q2FD(*i,p,c,s,f,d*) / ∑*c* ∑*s* ∑*f* ∑*d* Q2FD(*i,p,c,s,f,d*).

This provides a 5-dimensional matrix that sums to 1 for each of the products *i* produced in *p* thus allowing a consistent tracing of products and any associated indicators to final demand categories.

As footprint data are linked to the production process modeled at activity level we use the commodity shares in activities (COMM_SHR(c,i,a,r)) used earlier to split intermediate inputs over commodities in case of joint production to assign production activity footprints to produced commodities. We allow for two types of footprint data. A_FPRINT(*x,a,p*) defines footprints from set *x* at activity level *a*, while I_FPRINT(*y,k,a,p*) defines footprints from set *y* by intermediate input level *k* used in activity *a*. The latter is relevant only if the commodity share allocates some intermediate inputs to specific commodities instead of applying the same share across all intermediates (the default setting). We can then construct a set *n* of all footprint indicators by adding sets *x* and *y* making sure these are disjoint (i.e. footprints need to be defined either at activity or at intermediate level). We also create a temporary set *z* consisting of the first commodity from the commodity set to avoid double counting of activity level footprint data. We can then create a first matrix of tracing footprints from produced commodity to final demand (FOOTP_RAW(*n*,*i,p,g,s,t,d*)) by assigning activity and intermediate input footprints:

FOOTP_RAW(*x*,*i,p,g,s,t,d*) = ∑*c∈ g* ∑*f∈ t* FD_shr(*i,p,c,s,f,d*) \*[ ∑*a* ∑*z* COMM_SHR(*i,z,a,p*) A_FPRINT(*x,a,p*)]

FOOTP_RAW(y,*i,p,g,s,t,d*) = ∑*c∈ g* ∑*f∈ t* FD_shr(*i,p,c,s,f,d*) \*[ ∑*a* ∑*k* COMM_SHR(*i,k,a,p*) I_FPRINT(*y,k,a,p*)] where

where the set *n* of footprints combines activity level (*x*) and intermediate input (*y*) footprints. Set *g* groups consumed commodities in a more limited number of channels through which produced commodities end up in final demand, and *t* groups final demand categories. The footprint tracing matrix can easily get rather large, slowing down analysis without adding additional insights. We include the possibility to reduce the dimensions by two types of groupings. First is to group consumed commodities *c* by type *g*, for example distinguish only food versus non-food goods. Second is to aggregate the final demand categories in (sub) totals *t* (for example only computing total final demand footprints).

The final filter we apply to reduce the size of the footprint tracing matrix for final demand (FOOTP_FD(*n*,*j,p,g,s,t,d*)) is to limit the data to produced commodities *j* with non-zero data:

FOOTP_FD(*n*,*j,p,g,s,t,d*) = FOOTP_RAW(*n*,*j,p,g,s,t,d*)

where *j ∈ i* for which ∑*n* ∑*p* ∑*g* ∑*s* ∑*t* ∑*d* FOOTP_RAW(*n*,*i,p,g,s,t,d*) \<\> 0

This can greatly reduce the size of the matrix in case data are only provided for a small subset of commodities, for example metric tons of production from FAOSTAT which is only available for primary commodities. In case full details need to be kept the aggregated sets *g* and and *t* can be set equal to set c and *f* and the raw footprint data can be used to maintain all zero rows.



## GEMPACK implementation

This section describes how the mathematical formulation of the module is translated into GEMPACK code with specific pointers relevant for a GEMPACK-based implementation. The GEMPACK code described here is available from the BATmodule GitHub [#addlinktorepo]. Note that the implementation follows the BATModel coding guidelines, including a short code (MBL_ for material balances) added to module-specific elements to minimize the risk of duplicating names in target models. The code consists of three parts: (1) adding new quantity coefficients to the model database (MBL_DatabaseAddition), (2) add-one module for the target model 
updating the quantities with model variables (MBL_ModelAddition), (3) post-simulation calculation of material balances, Leontief inversion and footprints (MBL_PostSimBalancesAndFootPrints).

Each piece of code has been structured such that the links to target models is as straightforward as possible using the following sections:
- *files*: definition of input and output files needed by the module
- *sets & maps*: definition of sets and mappings used in the code, separating standard GTAP v7 definitions from new sets and mappings used in the module 
- *read data*: reading data needed to initialize the module
- *variables* : listing target model variables that are needed to update coefficients
- *section where adjustments are made (descriptive name used)*: section of the code where the actual changes and/or additions are made 
- *write statements*: writing the results to file.

The intention of these sections is to make the components of the code clear facilitating their inclusion in appropriate parts of the target model. For example the calculation of the quantities uses standard GTAP coefficients. If these are already present in the target model database preparation this section of the code does not need to be included. 


Code is provided in both Visual GTree (MBL_*.gmp*) and standard GEMPACK format (MBL_*.tab*). All file includes called by the Gtree file are located in the associated MBL sub-folder: MBL_dbase holds database extensions, MBL_code has add-on files for the target module, and MBL_poststim holds code for the post-simulation calculations.

## References

Alsamawi, Ali, Joy Murray, Manfred Lenzen, Daniel Moran, and Keiichiro Kanemoto. 2014. “The Inequality Footprints of Nations: A Novel Approach to Quantitative Accounting of Income Inequality.” PLoS One 9 (10): e110881. http://dx.doi.org.ezproxy.library.wur.nl/10.1371/journal.pone.0110881.

Antimiani, Alessandro, Ilaria Fusacchia, and Luca Salvatici. 2018. “GTAP-VA: An Integrated Tool for Global Value Chain Analysis.” Journal of Global Economic Analysis 3 (2): 69–105. https://doi.org/10.21642/JGEA.030202AF.

Britz, Wolfgang. 2022. “CGEBox – a Flexible and Modular Toolkit for CGE Modelling with a GUI.”

Fujimori, Shinichiro, Tomoko Hasegawa, Volker Krey, Keywan Riahi, Christoph Bertram, Benjamin Leon Bodirsky, Valentina Bosetti, et al. 2019. “A Multi-Model Assessment of Food Security Implications of Climate Change Mitigation.” Nature Sustainability 2 (5): 386–96. https://doi.org/10.1038/s41893-019-0286-2.

Gore, Tim. 2020. “Confronting Carbon Inequality: Putting Climate Justice at the Heart of the COVID-19 Recovery.”

Lenzen, Manfred, Arne Geschke, James West, Jacob Fry, Arunima Malik, Stefan Giljum, Llorenç Milà i Canals, et al. 2022. “Implementing the Material Footprint to Measure Progress towards Sustainable Development Goals 8 and 12.” Nature Sustainability 5 (2): 157–66. https://doi.org/10.1038/s41893-021-00811-6.

Malik, Arunima, Guillame Lafortune, Salma Dahir, Zachary A. Wendling, Sarah Carter, Mengyu Li, and Manfred Lenzen. 2021. “Making Globalisation and Trade Work for People and Planet: International Spillovers Embodied in EU’s Food Supply Chains.” Sustainable Development Solutions Network. https://irp.cdn-website.com/be6d1d56/files/uploaded/EU_FoodSupplyChains_9Dec2021%20FINAL.pdf.

Malik, Arunima, Guillaume Lafortune, Camille J Mora, Sarah Carter, and Manfred Lenzen. 2022. “International Spillovers Embodied in the EU’s Supply Chains -  Tracking Forced Labour, Accidents at Work and Climate  Impacts in the EU’s Consumption of Fossil and Mineral Raw Materials.” New York: Sustainable Development Solutions Network & The University of Sydney. https://resources.unsdsn.org/tracking-forced-labour-accidents-at-work-and-climate-impacts-in-eu-s-consumption-of-fossil-and-mineral-raw-materials.

Philippidis, George, Hugo Ferrer-Pérez, Pilar Gracia-de-Rentería, Robert M’barek, and Ana Isabel Sanjuán López. 2021. “Eating Your Greens: A Global Sustainability Assessment.” Resources, Conservation and Recycling 168 (May): 105460. https://doi.org/10.1016/j.resconrec.2021.105460.

Philippidis, George, Lindsay Shutes, Robert M’Barek, Tévécia Ronzon, Andrzej Tabeau, and Hans van Meijl. 2020. “Snakes and Ladders: World Development Pathways’ Synergies and Trade-Offs through the Lens of the Sustainable Development Goals.” Journal of Cleaner Production 267 (September): 122147. https://doi.org/10.1016/j.jclepro.2020.122147.

Rutherford, Thomas F. 2010. “Climate-Linked Tariffs: Practical Issues,” 28.

Stehfest, Elke, Willem-Jan van Zeist, Hugo Valin, Petr Havlik, Alexander Popp, Page Kyle, Andrzej Tabeau, et al. 2019. “Key Determinants of Global Land-Use Projections.” Nature Communications 10 (1): 2166. https://doi.org/10.1038/s41467-019-09945-w.

Van Der Mensbrugghe, Dominique. 2010. “Climate Change Policy Options for Asian Economies: Findings from an Integrated Assessment Model.” Asian Economic Policy Review 5 (1): 63–83. https://doi.org/10.1111/j.1748-3131.2010.01147.x.

Wiedmann, Thomas, and Manfred Lenzen. 2018. “Environmental and Social Footprints of International Trade.” Nature Geoscience 11 (5): 314–21. https://doi.org/10.1038/s41561-018-0113-9.

Xiao, Yanyan, Manfred Lenzen, Catherine Benoît-Norris, Gregory A. Norris, Joy Murray, and Arunima Malik. 2018. “The Corruption Footprints of Nations.” Journal of Industrial Ecology 22 (1): 68–78. https://doi.org/10.1111/jiec.12537.



