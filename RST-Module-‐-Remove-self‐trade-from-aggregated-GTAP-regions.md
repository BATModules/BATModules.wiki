![BATModel_logoroundsmall](https://github.com/BATModules/BATModules/blob/main/images/BATModel_logo_round_small.png)

# Remove self-trade from aggregated GTAP regions

*Modular enhancement of trade analysis with simulation models in GAMS or GEMPACK developed by Marijke Kuiper (Wageningen Economic Research)*

[Objective](#objective)
[ |  Applicability & incompatibilities](#applicability--incompatibilities)
[ |  Link to target model](#link-to-target-model)
[ |  Module description](#module-description)
[ |  GEMPACK implementation](#gempack-implementation)

[Links between module and target model](#figure-link-of-module-to-target-model) 
[ |  Target model database changes](#table-gtap-database-coefficients-adjusted-by-the-self-trade-removal-module)

## Objective

The standard GTAP data aggregation procedure joins  regional endowments while keeping within-region trade separate. This is conceptually inconsistent and complicates analysis of trade impacts by mixing within and between region trade. The self-trade removal module can be included in the data preparation process moving self-trade that appears when aggregating countries or regions to domestic supply. The resulting database will have zero trade within model regions, simplifying international trade analysis to trade between model regions.

## Applicability & incompatibilities

The code can be used as is on any GTAP derived aggregated database using the GTAP model V7 nomenclature in case of GEMPACK based programs. It will affect model behaviour through databased changes for models using the standard GTAP two-layer Armington whereby domestic commodities have a lower elasticity of substitution with a composite imported commodity (ESUBD) than the used for the upper nest where commodities from different regional sources are substituted (ESUBM). 

![GTAP_ArmingtonNests](https://github.com/BATModules/BATModules/blob/main/images/RST_Two_layer_Armington_GTAP_model.png)
###### Note: the Armington elasticities (ESUBM) in the GTAP V10 database vary from 1.8 to 34.4, the domestic/imported elasticity of substitution (ESUBD) varies from 0.9 to 17.2 over commodities.

In a standard GTAP database self-trade is part of qxs and this part of the domestic production can thus be substituted with imports at the higher ESUBM elasticity. At the same time its less accessible than domestic supply being part of the composite importedd substituted with domestic supply at the lower ESUBD elasticity. Moving self-trade to domestic demand halves this elasticity of substitution with other regions (ESUBD insteda of ESUBM applies), while removing the ESUBD elasticity for use of self-traded commodities now treated as domestic supply. Removing self-trade thus affects both the size of international trade flows as well as the ease of substitution between domestic and imported commodities, if default GTAP parameters are untouched. Furthermore trade taxes, domestic sales taxes and transport margins are adjusted in the process which may also affect model behaviour, especially in the case of trade policy simulations.


## Link to target model
The table below lists the standard GTAP (using v7 notation) headers and coefficients affected by the self-trade removal code. The figure summarizing the interactions between the target model and the module shows the absence of a feedback from the target model to the modules. It does not affect variable definitions, equations nor database structure used in the target model. Only the values in the reference database are adjusted.  
 
   
 #### *Table: GTAP database coefficients adjusted by the self-trade removal module*

 | Header | Coefficient | Description |
 | ------ | ----------- | ----------- | 
|VDFB | VDFB(c,a,r) | domestic purchases, by firms, at basic prices|
|VMFB | VMFB(c,a,r) | imported purchases, by firms, at basic prices|
|VDFP | VDFP(c,a,r) | domestic purchases, by firms, at producer prices|
|VMFP | VMFP(c,a,r) |imported purchases, by firms, at producer prices|
|VDGB | VDGB(c,r) | domestic purchases, by government, at basic prices|
|VMGB | VMGB(c,r) |import purchases, by government, at basic prices|
|VDGP | VDGP(c,r) | domestic purchases, by government, at producers prices|
|VMGP | VMGP(c,r) |import purchases, by government, at producers prices|
|VDPB | VDPB(c,r) | domestic purchases, by households, at basic prices|
|VMPB | VMPB(c,r) | import purchases, by households, at basic prices|
|VDPP | VDPP(c,r) | domestic purchases, by households, at producers prices|
|VMPP | VMPP(c,r) | import purchases, by households, at producers prices|
|VDIB | VDIB(c,r) | domestic purchases, by investment, at basic prices|
|VMIB | VMIB(c,r) | import purchases, by investment, at basic prices|
|VDIP | VDIP(c,r) | domestic purchases, by investment, at producers prices|
|VMIP | VMIP(c,r) | import purchases, by investment, at producers prices|
|VXSB | VXSB(c,s,d) | non-margin exports, at basic prices|
|VFOB | VFOB(c,s,d) | non-margin exports, at FOB prices|
|VCIF | VCIF(c,s,d) | imports, at CIF prices|
|VMSB | VMSB(c,s,d) | imports, at basic prices|
|VST | VST(m,r) | margin exports|
|VTWR | VTMFSD(m,c,s,d) | margins by margin commodity|

 

```mermaid
classDiagram

  Database <|-- Module 
  TargetModel <|-- Database

  Database: Trade within aggregated model regions moved to domestic purchases for intermediate and final demand categories
  Database: Trade taxes moved to domestic sales taxes
  Database: Associated flows to and from the global transport pool moved to either domestic demand or bilateral trade in margin commodities

  TargetModel: Models using GTAP data

  Module: RST - Remove self-trade
```
 #### *Figure: Link of module to target model*

## Module description
This section describes (1) how the module extends existing modelling approaches and the literature it builds upon; (2) a SAM-based step-wise conceptual description of the module; (3) a mathematical description of the adjustment process; (4) data and parameters needs with potential sources; (5) benchmarking considerations. This text draws heavily on Kuiper, M (in preparation).

### Motivation and context
The standard GTAP data aggregation procedure (GTAPagg,
 Horridge (2019)) is commonly used to compress the GTAP database into a more manageable size for analysis. This procedure reduces the number of regions (160 in the latest GTAP release (Aguiar et al. 2022)), commodities and if desired endowments by combining them in aggregate groups. In this process regional endowments are joined while within-region trade is kept as a separate trade flow. This asymmetric treatment is conceptually inconsistent and complicates analysis of trade impacts as well as tracing direct and indirect impacts through global value chains. 

In the aggregation process endowments of database regions (hereafter referred to as DREG) are summed to compute the total endowments of the aggregated regions used in the model (hereafter referred to as REG). This implicitly assumes full mobility of all endowments within REG. For example, a REG region combing all high-income countries (HICC) has the sum of land, labour, capital and natural resources of the constituting DREG regions. This pooling of endowments increases production responses as endowment combinations available at REG level are not available at the original DREG level. Alongside the far-reaching assumption on endowment availability the GTAPagg maintains a separation between domestic and international trade within REG regions. Continuing the HICC example, this implies that domestic (i.e. DREG) intermediate and final demand is kept separate from the summed imports from DREGs constituting the HICC region. In the aggregated GTAP database this is visible self-trade, bilateral trade from HICC to HICC, in all headers with bilateral trade data. Note that in the disaggregated GTAP database there may also be trade flows within the aggregate “x..” regions comprising 2 or more countries.

The asymmetric treatment of endowment and trade is conceptually inconsistent as the introduction of self-trade introduces a within-region distinction on production destination that is not used at the production side. In other words, DREGs within a REG can freely use each other’s endowments (the pooling of endowments assumption), but somehow maintain a separation between domestic and foreign demand within the aggregated REG to which they belong. Self-trade also complicates analysis as one may wonder if trade within REG should be included as the more obvious interpretation of international trade in an aggregated model is trade between but not within model regions. Removing self-trade from the model database simplifies the analysis of impacts by more consistent definition of between and within-region impacts. 

This self-trade removal module provides a database adjustment procedure to remove internal trade while providing information on the size of adjustments to inform model parameter adjustments or trade scenario quantification. It takes the position that regional model aggregation are defined such that all relevant trade interactions for the research question at hand are captured by the choice of REG. There is thus no need to trace self-trade within REG. Note that an alternative approach to dealing with the inconsistency between endowment and trade aggregation assumptions would be to add a regional index to all endowments and develop an elaborate nested production function to limit the substitutability of endowments To our knowledge only a working paper on removing self-trade by Hamdi-Cherif and Ghersi (2012) is available. It follows the same line of reasoning with some minor differences which we point out when describing our conceptual approach. While they do provide code to implement the removal it is SciLAb (freeware version of MatLab) not in a language commonly used by CGE modellers (GAMS or GEMPACK).  


### *A SAM-based approach to self-trade removal*
While the self-trade code does not require a SAM, describing the adjustments with an example framed as a SAM terms eases the exposition. Adjusting the database for self-trade is not a straightforward netting of trade flows as we need to handle associated taxes, subsidies and transport costs as well to maintain a balance database. Figure 1 summarizes the adjustment process outlined below in a step-by-step description. These steps are used to structure both the conceptual description and the accompanying GEMPACK code to implement the self-trade removal from a GTAP database. In the description below we refer to entries in the SAM by row (r#)  and column (c#) number to ease navigation of Figure 1.  Arrows with a + (-) sign are used to indicate which SAM entries are increased (decreased) to maintain a balanced dataset. 

![SAM adjustments To remove self-trade](https://github.com/BATModules/BATModules/blob/main/images/RST_SAMadjustmentsForRemovingSelffTrade.png)

###### Note: The column with sets refers to the dimension of each account in the GTAP database: *c* = commodities (COMM), *a* = activities (ACTS), *e* = endowments (ENDW), *r* = region (REG), *m* = margin commodities (MARG). The coloured arrows with numbers refer to the steps in the database adjustment described in the main text.  Source: adapted from Table 1 in McDonald and Thierfelder (2004).

*Step 1* is to move export duties (r9,c2) on self-trade to import duties (r8,c1) on self-trade as these are easier to reallocate later on. Not removing export duties from the f.o.b. self-trade flows, as Hamdi-Cherif and Ghersi (2012) do, complicates intermediate demand adjustments by creating a circular adjustment in the activity accounts. They solve this by creating a new account to hold these taxes, but we find it more straightforward to group them with import duties. Both involve payments to self for self-trade so can be treated the same, simplifying the adjustments. As with all adjustments we store the initial value of the total export duties and the tax rate over f.o.b. so these can be used to define scenarios for within REG trade without expanding the dimensions of the SAM more than needed for most analyses. In terms of Figure 1 the export subsidies on self-trade are no longer implicit in f.o.b trade flows (r2,c18) but instead are captured by the increased import duties, leaving the column total of imports (c1) untouched. Shifting tax incomes of the regional household accordingly results in a balanced SAM.  

*Step 2* prepares for data adjustment by computing various coefficients from the SAM used throughout the adjustment process. For ease of exposition and coding we define a set *f* of final demand consisting of the private household, government and investment demand. The combination of activities *a* and final demand *f* then covers all agents being either firms demanding intermediate demand or final demand categories. We then define the f.o.b value of self-trade (r2,c18 or r18, c1) which now excludes export duties, value of associated import duties (r8,c1) which now include export duties on self-trade and the value of transport margins associated with self-trade (r18,c1).  

The SAM records the total amount of trade by region *d* from region *s*, but does not specify which agent in d imports from which region *s*. Following the standard GTAP model we assume each agent imports the same regional mixture of imports. Hence we allocate the self-trade proportionally to the share of each agent in total imports of commodity *c*. Similarly, import sales taxes paid by agents (r10) are not source region specific and hence are allocated proportionally based in the self-trade shares in total value of imports at basic prices (the basis for the import sales tax). These can be computed by summing import duties (r8,c1), import margins (r16,c1) and f.o.b imports (r18,c1) for self-trade, and divide by the total value of imports (sum c1).  

While the SAM holds demand for transport margins by commodity and source region of imports, it does not record the supplying region for these transport services. Again using proportionality we compute the share of each region in transport of self-trade flows using their respective contributions to the global pool of transport services (r2,c17). Knowing the suppliers of transport services, total demand for transport margins on self-trade and the share of each agent in import demand we can compute the demand for transport services from transporting region *t* by agent *a* in destination region *d* associated with self-trade.  

*Step 3* then returns to the data adjustments by moving self-trade imports to domestic demand. Import duties and self-trade f.o.b. values are removed from import demand by agent (r1) based on their shares in imports. The f.o.b import values are added to the domestic demand by agent (r2), while the import duties are added to the domestic sales tax by agent (r11). Commodity imports (exports) at f.o.b values and associated import duties on self-trade are then removed. Adjusting the tax incomes of the regional household accordingly results in a balanced SAM.

*Step 4* addresses the import sales taxes paid by the agents on self-trade. These are not source-region specific as agents demand a single composite import. We thus compute the amount of import sales tax from the own self-trade share in total import and move this amount to domestic sales taxes. As we shift taxes within each agent’s account the SAM is balanced again after adjusting the tax incomes of the regional household.  

*Step 5* completes the self-trade removal by adjusting international transport margins. Transport margins on self-trade are removed from the import account (r16,c1) and added to imports of transport services from other regions (r1) and to use of domestic transport services in case these transport services are supplied by the own region (agent entries in r2). The distribution of transport services over regions is done based on the regional contribution to the global pool of transport services (r2,c17). As we transform an indirect supply of transport services through the global pool into a direct demand for transport services, we need to reduce the contributions to the global pool as well (r2,c17). Note that this is the only instance where the self-trade adjustments affect the SAM of other regions. SAMs remain balanced as we increase direct bilateral exports of transport services by the same amount as the total reduction in supply to the global pool. The global transport services pool also remains balanced as it shrinks by the same amount as the total decrease in demand for transport services on self-trade. We do need to adjust the imports of transport services from the global pool (r17,c16) by removing the transport services on own trade. Furthermore, moving transport services from the global pool to direct imports requires adjustments of their trade balances (r15,c17 and r15,c18). As there are no taxes on international transport margins we do not need to adjust the tax accounts of the regional household.  

While Figure 1 illustrates the many entries in the SAM that are adjusted it should be noted that these are all movements within accounts. Total values of activities, income or investment remain the same as before the adjustment. By storing the data on taxes that are moved from imports to domestic the adjusted database file we provide information to for example simulate a reduction in internal tariffs as will be further explored in the stylized application below.  

### Data and parameter needs
The module adjust standard coefficients in GTAP (derived) databases and does not require any additional data.  

### Benchmarking
The module does not require additional benchmarking but may indirectly affect benchmarking results by altering the reference database.

### Mathematical description of the GTAP database adjustments
This section describes the self-trade removal in terms of the GTAP v7 database headers. We will use the following indices with each coefficient: *c* = commodities (COMM), *a* = activities (ACTS), *r*, *s* or *t* = region (REG), *m* = margin commodities (MARG).  

#### *Step 1: Move export taxes (subsidies) on self-trade to import duties*
The value of export duties on self-trade (TEE_s) in region r can be computed as VFOB(c,r,r) – VXSB(c,r,r). These are deducted from the value of self-trade VFOB(c,r,r), removed from the database by setting VXSB(c,r,r) equal to VFOB(c,r,r) and adding them to import duties on self-trade VCIF(c,r,r).  

#### *Step 2: Compute data needed in the adjustments*
We use various coefficients to store initial values linked to self-trade values that are needed to adjust the GTAP coefficients: total value of self-trade VFOB_s(c,r) = VFOB(c,r,r), import duties TMM_s(c,r) = VMSB(c,r,r)-VCIF(c,r,r), transport margins VTMFSD_s(c,m,r) = VTMFSD(c,m,r,r).  

To ease computations, we define a set final demand *f* consisting of the private household (hh), government (govt), and investment (cgds). Joining this with the GTAP activity set (ACTS) gives the set of agents *g*. Using this set we collect the demand for imports by all agents in IMPDEST(c,g,r) from the respective headers for activities VMFB(c,a,r), private demand VMPB(c,r), government demand VMGB(c,r) and investment demand VMIB(c,r). Then the shares of each agent in total import demand shr_IMP(c,g,r). Multiplying shr_IMP(c,g,r) with VFOB_s(c,r) provides the total value of self-trade by agent VFOB_a(c,g,r). Multiplying it with TMM_s(c,r) yields the value of import duties by agent TMM_a(c,g,r). 

To determine the share of import sales taxes to move we first compute the regional shares in imports from source region *s* in destination region *d* (shr_VMSB(c,s,d)). We then collect the source-generic but agent- and commodity- specific value of import sales taxes TSSM(c,g,r) from the respective headers for activities (VMFP(c,a,r)-VMFB(c,a,r)), private household (VMPP(c,r)-VMPB(c,r)), government (VMGP(c,r)-VMGB(c,r)) and investment (VMIP(c,r)-VMIB(c,r)). Multiplying self-trade shr_VMSB(c,r,r) with TSSM(c,g,r) then yields the amount of import sales taxes to be moved by agent and commodity TSSM_a(c,g,r).  

For adjustments of international transport margins we need to determine the regional share in the global pool of transport services shr_VST(m,t) as VST(m,t)/ ∑r VST(m,t) where t denotes the transporting region. We also compute the total increase in demand for transport services by agent VTWR_a(c,m,g,r) by multiplying shr_IMP(c,g,r) with VTMFSD_s(c,m,r). We can then construct the bilateral demand for transport services by agent TRANS(m,g,t,r) by multiplying shr_VST(m,t) with ∑c VTWR_a(c,m,g,r). This then needs to split in demand for transport services from region s not r TRDTRANS_a(m,g,t,r) and transport services from r demanded in r DTRANS_a(m,g,r).  

#### *Step 3: Move self-trade values and associated import duties to domestic demand*  
We adjust imports demanded by agent from the respective coefficients at basic and producer prices. For conciseness we use # to refer to the respective coefficients for each agent (F for activities, P for private households, G for government and I for investment) and use index g to denote agents although for the final demand categories these are kept in separate coefficients for each final demand category. Self-trade is removed from imports at basic prices VM#B(c,g,r) and producer prices VM#P(c,g,r) by deducting the value of trade VFOB_a(c,g,r) and associated duties TMM_a(c,g,r). We then add the value of trade VFOB_a(c,g,r) to domestic demand at basic prices VF#B(c,g,r). To increase the domestic sales tax domestic demand at producer prices VD#P(c,g,r) is increased by both VFOB_a(c,g,r) and TMM_a(c,g,r). We then remove self-trade and the associated duties from bilateral trade coefficients by reducing VMSB(c,r,r) with VFOB(c,r,r) and ∑g TMM_a(c,g,r), and setting VCIF(c,r,r) equal to VMSB(c,r,r,). Finally self-trade values VFOB(c,r,r) and VXSB(c,r,r,) are set to zero which removes the value of trade and the import duties from the database.  

#### *Step 4: Move import sales tax on self-trade to domestic sales tax*  
Sales tax adjustments are a straightforward deduction of TSSM_a(c,g,r) from the import values at producer prices VM#P(c,g,r) and adding them to domestic values at producer prices VD#P(c,g,r). 

#### *Step 5: Move margins to direct demand for transport services*  
We start by removing margins on self-trade by setting VTMFSD(m,c,r,r), VMSB(c,r,r) and VCIF(c,r,r) to zero. We then remove the self-trade margins by agent VTWR_a(c,m,g,r) from the imports at basic VM#B(c,g,r) and producer VM#P(c,g,r) prices. Total margins supplied by other regions ∑tTRDTRANS_a(m,g,t,r) are added to import demand for transport services at basic VM#B(m,g,r) and producer prices VM#P(m,g,r). Demand for transport services supplied by the own region DTRANS_a(m,g,r) is then added to domestic demand at basic VD#B(m,g,r) and producer VD#P(m,g,r) prices.

The last step is to adjust the global pool of transport services. First we adjust the supply to the global pool by each region r VST(m,r) by deducting the domestic demand for transport services linked to self-trade by each agent ∑gDTRANS_a(m,g,r) in region *r*. We then add the total demand for imports ∑gTRDTRANS_a(m,g,t,r) to the bilateral trade in transport services VFOB(m,s,r) and VXSB(m,s,r). Finally we adjust the regional supply to the global pool of transport services VST(m,t) by deducting the additional import demand over all regions and agents ∑r ∑gTRDTRANS_a(m,g,t,r).




*Table: Module sets*

 | Index | Description | GAMS | GEMPACK |
 | ---- | ---- | ---- | ---- |
 | *c* | Commodities |  | COMM |
 | *a* | Activities |  | ACTS |
 | *r, s, t*| Regions |  | REG |
 |*m* | Margin commodities | | MARG |
 | *f* | Final demand categories |  | RST_FINDEM |
 | *g* | Agents (intermediate & final demand) |  | RST_AGT |
  
  
 *Table: Module-specific coefficients*

 | Coef. | Description | GAMS | GEMPACK |
 | ---- | ---- | ---- | ---- |
 | shr_SLFTRD(c,r) | Share of self-trade in total imports by commodity c and region r |  | RSTshrSLFTRD(c,r)|
 | TEE_s(c,r) | Export tariffs on self-trade moved to domestic sales (mil. $) |  |RST_TEE_s(c,r) |
 | VFOB_s(c,r) | Self-trade of c within region r at FOB prices (mil. $) |   | RST_VFOB_s(c,r) |
 | TMM_s(c,r) |  Self-trade import tariffs on c within region r (mil. $) |  |RST_TMM_s(c,r) |
 | VTMFSD_s(c,m,r) | Use of margin m for self-trade within region r (mil. $) |  |RST_VTMFSD_s(c,m,r) |
 | IMPDEST(c,a,r) | Import of c by agent a in region r (mil. $) |  | RST_IMPDEST(c,a,r) |
 | shr_IMP(c,g,r) | Share of agent g in imports of c by  region r |   |RST_shr_IMP(c,g,r) |
| VFOB_a(c,g,r) | Self-imports of c by agent g in r (fob, mil. $) |  | RST_VFOB_a(c,g,r) |
| TMM_a(c,g,r) | Import duties on self-trade of c allocated by agent g in r |  | RST_TMM_a(c,g,r) |
| shr_VMSB(c,s,d) | Share of source region s in imports of c by d |  | RST_shr_VMSB(c,s,d) |
| TSSM(c,g,r) | Source-generic user-specific tax on self imports of c by g in r  (mil. $) |  | RST_TSSM(c,g,r) |
| TSSM_a(c,g,r) |  Import sales tax associated with self trade of c by g in r (mil. $) |  | RST_TSSM_a(c,g,r) |
| TSSD_o(c,g,r) | Domestic sales tax by agent in the original database (mil. $) |  | RST_TSSD_o(c,a,r) |
| TSSD_e(c,g,r) | Export duties on self-trade moved to domestic sales tax by agent (mil. $) | | RST_TSSD_e(c,a,r)
| TSSD_m(c,g,r) | Import duties on self-trade moved to domestic sales tax by agent (mil. $) |  | RST_TSSD_m(c,a,r) |
| TSSD_s(c,g,r) | Import sales tax on self-trade moved to domestic sales by agent (mil. $)| | RST_TSSD_s(c,a,r) |
| r_tssd_o(c,g,r) | Domestic sales tax rate (%) by agent in original database | |RST_r_TSSD_o(c,a,r)|
| VDB(c,g,r) |  Domestic sales by agent at basic prices (mil. $) |   | RST_VDB(c,g,r) |
| r_tssd_o(c,g,r) |  Domestic sales tax rate by agent in original database (%) |  | RST_r_tssd_o(c,g,r) |
| shr_VST(m,r) | Share of each region r in total margin supply (global pool)|   |RST_shr_VST(m,r) | 
| VTWR_a(c,m,g,r) | Allocate margins to agents based on import shares (mil. $)| | RST_VTWR_a(c,m,g,r) |
| TRDTRANS_a(m,g,s,r) | Additional bilateral trade in transport services  (mil. $)| | RST_TTRANS_a(m,g,s,r) |
| DTRANS_a(m,g,r) |  Additional domestic use of transport from margins (mil. $)|  | RST_DTRANS_a(m,g,r) |
| chk_PVST(m) | Check if supply = demand for global margin pool | | RST_chk_PVST(m) |
| TSSD_f(c,g,r) | Domestic sales tax by agent in after adjustment (mil. $) | | RST_TSSD_f(c,g,r) |
| chk_TSSD_f(c,g,r) | Check decomposition of the domestic sales tax by agent (close to 0)|  | RST_chkTSSDf(c,g,r)|
|TSSD_n(c,g,r) | Domestic sales tax by agent in the new database (mil. $) | |RST_TSSD_n(c,g,r) |
| r_tssd_n(c,g,r) | Domestic sales tax rate by agent in new database (%) | | RST_r_tssd_n(c,g,r) |



## GEMPACK implementation
This section describes how the mathematical formulation of the module is translated into GEMPACK code with specific pointers relevant for a GEMPACK-based implementation. Note that the implementation follows the BATModel coding guidelines, including a short code(RST for remove self-trade) added to module-specific elements to minimize the risk of duplicating names in target models. The GEMPACK code described here is available from the BATmodule GitHub [#addlinktorepo].  

The database adjustment code can either be integrated in target model specific data prepaparation steps, which should be facilitated keeping file and set definitions and the reading of standard GTAP data separate from the database adjustment. For convenience we also list the file names, sets and standard GTAP coefficients used in the module below to ease  a check with model-specific naming conventions. Alternatively the code can be run stand-alone on a standard database as generatedd by GTAPagg.  

The code only generates a new RST_BaseData.har file. For use in a modelstandard GTAP v7 model the matching RST_BaseView.har and RST_BaseRates.har files need to be generated by running the standard GTAP view code with RST_BaseData.har. 

### Structure of the code
Code is provided in both Visual GTree (RST_RemoveSelfTrade.gmp) and standard GEMPACK format (RST_RemoveSelfTrade.tab). All file includes called by the Gtree file are located in the RST sub-folder.

### File definitions
The self-trade module uses the following standard GTAP database files:
- GTAPSETS: Standard GTAP set file
- GTAPDATA: Standard GTAP BaseData file

Results from the database adjustments are stored in:
- CHECK: File to check coefficientc used in adjustments
- DATA: Adjusted GTAP basedata file

### Set definitions
The following standard GTAP v7 sets are used in the module:
- REG: Regions
- COMM: Commodities
- MARG: Margin commodities
- ACTS: Activities
- ENDW: Endowments

Module specific sets use a RST_ prefix to reduce the likelihood of using a pre-existing name in the target model:
- RST_FINDEM: hardcoded three final demand categories (hh,govt,cgds)
- RST_AGT: all agents, combines RST_FINDEM and ACTS sets

### Coefficients
Apart from the module-specific coefficients defined in the table above the module requires standard GTAP headers. These are already list under the links to target model above as these headers all are adjusted by the removal of self-trade.

### Solving with the new module
The database adjustment has been structured such that no new headers are defined. The adjusted data thus can be used as is in a standard GTAP v7 model.

It should be noted that depending on the importance of self-trade in aggregated regions the model behaviour may be altered. Specfically it may become (substantially) less easy to substitute self-traded output from aggregated region *r* with imports from other regions as this has now been moved to domestic demand governed by the lower ESUBD elasticity in the standard GTAP model. For information the share of self-trade in total imports is provided in the adjusted database. In case of high shares one may consider increasing the relevant ESUBD paramters, moving it closer to ESUBM.  

Additionally, by altering the composition of trade flows and the associated import and export taxes the impact of for example trade liberalization scenarios may differ compared to the similar shocks in the standard model. To explore the importance of these changes the standard BaseRate.har file may be compared to teh adjusted RST_BaseRate.har file (requiring the use of GTAPVIEW code on teh RST_BaseData.har file).

## References
Aguiar, Angel, Maksym Chepeliev, Erwin Corong, and Dominique van der Mensbrugghe. 2022. ‘The Global Trade Analysis Project (GTAP) Data Base: Version 11’. Journal of Global Economic Analysis 7 (2). https://doi.org/10.21642/JGEA.070201AF.

Hamdi-Cherif, Meriem, and Frédéric Ghersi. 2012. ‘Correcting the “self-Trade” Issue in the GTAPAgg Software - Technical Paper’. https://hal.archives-ouvertes.fr/hal-00866558

Horridge, Mark. 2019. ‘Chapter 5: GTAPAgg2 Data Aggregation Program’. Center for Global Trade Analysis. Center for Global Trade Analysis. Center for Global Trade Analysis. 2019. http://www.gtap.agecon.purdue.edu/resources/res_display.asp?RecordID=5930.

McDonald, Scott, and Karen Thierfelder. 2004. ‘Deriving a Global Social Accounting Matrix from GTAP Versions 5 and 6 Data’. GTAP Technical Paper 22. Purdue: GTAP. https://www.gtap.agecon.purdue.edu/resources/res_display.asp?RecordID=1645

Kuiper, Marijke (in preparation). ‘Removing self-trade from aggregated GTAP regions’.


![BATModel_EUAcknowledgement](https://github.com/BATModules/BATModules/blob/main/images/BATModel_EUAcknowledgement_bottom.png)