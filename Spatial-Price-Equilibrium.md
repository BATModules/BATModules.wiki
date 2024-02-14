![BATModel_logoroundsmall](https://github.com/BATModules/BATModules/blob/main/images/BATModel_logo_round_small.png)

# A Spatial Price Equilibrium (SPE) trade module
_By [Wolfgang Britz](https://www.ilr1.uni-bonn.de/en/about-us/staff/wolfgang-britz) (Bonn University, Germany), [Shon Ferguson](https://sites.google.com/view/shonferguson/home) (Swedish University of Agricultural Sciences), [Anna Andersson](https://agrifood.se/staffDetail.aspx?fKeyID=54) and [Torbjörn Jansson](https://agrifood.se/staffDetail.aspx?fKeyID=16) (both at AgriFood Economics Centre and Swedish University of Agricultural Sciences, Sweden)_

#### Contents
[Introduction](#introduction) | [Objectives](#objectives) | [Mathematical description](#mathematical-description) | [Parameters and data needs](#parameters-and-data-needs) | [Accounting for model specifics](#accounting-for-model-specifics) | [Benchmarking](#benchmarking) | [Technical documentation](#technical-documentation) | [Estimations of trade costs](#estimations-of-trade-costs) | [References](#references) | [Appendix](#appendix)

## Introduction
This document provides a documentation of the Spatial Price Equilibrium module which transfers the conceptual and methodological developments from Task T2.2 by UBO and Task 2.3 by SLU into a BATMODEL module realized in GAMS. The module was tested both with CGEBox (Britz and Van der Mensbrugghe 2018) as a GTAP based Computable General Equilibrium (CGE) and the Partial Equilibrium (PE) model [CAPRI](https://www.capri-model.org) for agro-food markets. As this is the first draft of a module documentation and the first module implementation in Task T7.2 of BATMODEL, it is rather detailed with regard to the technical implementation.

In the following text, a target model denotes the existing PE or CGE model into which a BATMODEL module shall be integrated. The development process in BATMODEL ensures that the implementation of each module in at least two target models is tested. The first one is the PE or CGE model where a related modelling team is involved in the conventional, methodological and technical work in one for the working packages 1-6 underlying the module, the second and further ones were agreed during the proposal writing and documented in the DOW. It is generally ensured that not all tested target models use the same Algebraic Modelling Language (GAMS or GEMPACK).

This module is hence to some degree an exception as Task 2.2 and Task 2.3 both develop a solution around the same methodological core, but matching either the implementation in a PE or CGE. This provides a kind of natural test ground for the test of a modular implementation.

[Go to top of page](#contents)

## Objectives
The objective of the BATMODEL SPE Module is to depict the composition of bi-lateral import shares for a product as a cost minimization problem under the assumption of homogenous products (i.e. no quality differentiation according to the origin). The resulting spatial arbitrage conditions of the Kuhn-Tucker-Type are at the core of the so-called Takayama-Judge type of trade models (Takayama and Judge 1964). The spatial arbitrage solution has two advantages over the usual Armington implementation based on Constant-Elasticity-of-Substitution functions. First, as it implies a homogenous product quality of all imported quantities independent from where they stem, adding up of the individual bi-lateral import quantities to total imports is guaranteed, in opposite to the non-linear utility or production possibility CES aggregator. Second, and even more important, it allows for emerging and vanishing trade flows.

This solution is not very frequent in PE and CGE work, for three main reasons. First, if no explicit welfare maximization over a set of (in)equalities is performed, it leads to a not strictly-convex set of FOC equations which renders its solution numerically challenging. Second, its calibration to given observation on bi-lateral trade is challenging as it excludes, for instance, counter trade, while the FOC conditions are regularly violated for observed data. Third, important data such as on trade cost and protection level are missing for unobserved flows and must be derived (respectively assumed) if the possibility of emerging trade flows shall be used.

Anania 2010 developed a single market model for Bananas based on spatial arbitrage. Nolte et al. 2012 depicted in detail the EU sugar market with its A,B, and C sugar production and related quota regimes in a SPE model. Similarly, Wieck et al. 2012 analysed regulatory policies related to avian influenca in a single market SPE model, with a methodological focus of calibrating the model to observed trade flows. Related to this, Jansson and Heckelei 2009 propose a trade cost estimator.

The sole larger scale agro-food modelling system in the European research community using the spatial arbitrage condition embedded in the SPE framework is GLOBIOM (Valin et al. 2013). Similar to what is proposed in here and inspired by Positive Mathematical Programming (Howitt 1995), GLOBIOM let per unit transport costs increase in traded quantities.

[Go to top of page](#contents)

## Mathematical description
Let $rImpSpe$  denote importer and $rExpSpe$ exporter regions, $iSpe$ the product and $tSpe$ the solved time point. $xmtSpe$ denotes the total (given) import quantity and $xwSpe$ a vector of (potential) bilateral import quantities.
Product homogeneity implies adding up from bi-lateral import flows on the RHS to total import quantity on the LHS:

Eq. 1

   $$ xmtSpe_{rImpSpe,iSpe,tSpe} = \sum_{rExpSpe} xwSpe_{rExpSpe,iSpe,rImpSpetSpe} $$

Note again that some of the trade flows $xwSpe$ might be zero in the final solution.

We assume that bi-lateral per unit trade cost respectively resource demands $trdCostSpe$ are a function of trade quantities to introduce stronger changes in bi-lateral import prices to changes in bi-lateral trade flows than usually found in PE and CGE models. Otherwise, it will be almost impossible to find a stable solution without infeasibilities:

Eq. 2

   $$ trdCostSpe_{rExpSpe,iSpe,rImpSpe,tSpe} = f\left( xwSpe_{rExpSpe,iSpe,rImpSpetSpe} \right) $$

The exact form of these equations is model specific, i.e. the equation(s) must be provided by the target model. An implementation for CGEBox is documented which fits the way transport margins are modelled in CGE models of the GTAP family.
Given bi-lateral transpost cost $trdCostSpe$ as defined by the equation (2), the cost, insurance and freight (c.i.f.) price $pmCifSpe$ can be defined from free on board prices $peFobSpe$:

Eq. 3

   $$ pmCifSpe_{rExpSpe,iSpe,rImpSpe,tSpe} = peFobSpe_{rExpSpe,iSpe,rImpSpe,tSpe} + trdCostSpe_{rExpSpe,iSpe,rImpSpe,tSpe} $$

At given c.i.f. prices $pmCifSpe$ and given ad-valorem tariffs $aveTarSpe$, cost minimization implies that all realized import flows deliver at the same price $pmtSpe$ which is equivalent to the price of the minimum cost provider. Bi-lateral import flows with a higher price must be zero by definition as depicted by the following orthogonality expression:

Eq. 4

   $$ pmCifSpe_{rExpSpe,iSpe,rImpSpe,tSpe} \left( 1+ aveTarSpe_{rExpSpe,iSpe,rImpSpe.tSpe} \right) \lt pmtSpe_{rImpSpe,iSpe,tSpe} \perp xwSpe_{rExpSpe,iSpe,rImpSpetSpe} $$

This Kuhn-Tucker-Karush relation (the product of the variable and the equation slack is zero) is not strictly convex as all derivatives become zero at the final solution: if the slack is zero, there is no change in the equation if the variable is moved and vice versa. We will come back to this challenge for gradient based solvers below.

[Go to top of page](#contents)

## Parameters and data needs
The SPE model with increasing trade costs needs additional data compared to traditional Armington style models, because it does not only require information on per unit trade costs, but also on how quickly the marginal trade costs increase as a function of trade volume. Depending on the functional form chosen for the implementation of the trade cost function (2), the type of information required can be slightly different, and may include cross-flow terms, cross product terms, or information about the second-order derivatives of the trade cost function.

Information for the parameterization can come from several sources, including (but not exclusively) (a) direct estimation of the trade cost function using information on trade volumes and price differentials, (b) imputed values from considerations such as plausible elasticities. In this project, for the CAPRI implementation, we initially attempted to use approach (a), but were unable to find stable and significant estimates that had the useful (positive) sign for the the derivative of the marginal trade costs. A brief report on those estimation attempts is found at the end of this documentation. Consequently, both implementations here (CAPRI and CGE-BOX) currently rely on assumptions that give numerically stable systems.

[Go to top of page](#contents)

## Accounting for model specifics
The non-specified trade cost equation (2) shown above highlights a key challenge for a transferable implementation of modules in general. Technical solutions have been found, as discussed below, to bridge differences in model mnemonics and name-spacing. But there are instances where the targeted model types differ in structure to an extent where a general solution is not possible. Here, it must become possible to introduce in an easy way the model specifics in the general code. The use of **globals** in GAMS (which are just text replacements) to add equations to a model can help here.
Another useful outcome of the trial implementation in CGEBox and CAPRI is the finding that it might be beneficial to leave the tested target model specifics in the GAMS code based on **$ifthen … $else** structures. With this, during the development and testing phase, coders can continue to use the versioning system without the need of repeated integration of model specifics in the module code. Even more important, later users working with another target model can use these existing implementations as useful examples.

[Go to top of page](#contents)

## Benchmarking
### FOC conditions
The benchmarking requires that FOC conditions according to equation (4) hold at the observed data. This is however usually not the case for the observed given f.o.b and c.i.f. plus tariff prices. One possibility consists of modifying the per unit trade costs in (3) to achieve this. This is a potential solution for PE models where these transport costs are not linked to other markets depicted in the model itself. But even in a PE, unrealistic per unit transport might result.

For CGE models, changes to the per unit transport cost imply that also global demand for transport services would change, destroying the balanced data set. In opposite to PE models, the bi-lateral and total import quantities in a CGE model are usually not defined in physical quantities, but in constant USD. With f.o.b. prices set to unity at the benchmark, it is actual not possible to check if (4) holds in the “real world” as unit values (value of the trade flow divided by traded quantity) are not part of the global data set used in CGE modelling. We therefore propose for CGE models an (uncontrolled) alignment at the benchmark by a derived “unit value” multiplier called $p \textunderscore speCal$:

![Code showing computation of calibration parameter speCal](https://github.com/BATModules/BATModules/blob/main/SPE/img/wiki-specal-def.png)

### Unobserved flows
Price and transport costs for non-observed flows are usually unknown, but must be introduced into the modelling framework in order to model emerging trade flows. In the typical data bases, neither estimates of trade cost nor of trade protection are available …

[Go to top of page](#contents)

## Technical documentation
The technical documentation discusses the implementation of the SPE module in CGEBox and in CAPRI to show how the modularisation and transferability is achieved for the GAMS code.

### Variable mapping
The symbols in the GAMS code follow to the extent possible the mathematical notation shown above. To allow linking the module into an existing trade model macros are defined which provide the namespace mapping and allow a different ordering of the indices compared to what is used in the module, for instance:

**CGEBox**

    $$macro m_xmtSpe(speRegImp,spePro,speTCur)       xmt(speRegImp,spePro,SpeTCur)
    $$macro m_xmtSpe_Scale(speRegImp,spePro,speTCur) xmt.scale(speRegImp,spePro,SpeTCur)

**CAPRI**

    $$macro m_xmtSpe(speRegImp,spePro,speTCur)       v_arm2Quant(speRegImp,spePro)
    $$macro m_xmtSpe_Scale(speRegImp,spePro,speTCur) v_arm2Quant.scale(speRegImp,spePro)

Note that the macro facility in GAMS does not allow suffixed fields like $.lo$ etc., $m \textunderscore xmtSpe.lo$, which implies that for each field (.l, .lo, .scale, .range etc.) used with a variable, a separate macro must be defined.

### Set mapping
Namespace alignment for sets is realized via alias statements in GAMS:

**CGEBox**

    *
    * --- export and import regiogns
    *
      alias(speRegExp,speRegImp,rNat);
    *
    * --- general definitions of products in SPE model (no dynamic set allowed)
    *
      alias(spePro,spePro1,i);
    *
    * --- current products in SPE model
    *
      alias(speProCur,iSpe);
    *
    * --- non-dynamic set for all time points
    *
      alias(speT,t);
    *
    * --- dynamic set for benchmark time point
    *
      alias(speT0,t0);
    *
    * --- dynamic set for current simulation time point
    *
      alias(speTCur,ts);
    *
    * --- dynamic set for all simulation time points
    *
      alias(speTSim,tSim);

**CAPRI**

    * --- Regions of the SPE model mapped to the parent model regions
       alias(speRegExp,speRegImp,rm);
 
    * --- general definitions of products in SPE model (no dynymic set allowed)
       alias(spePro,spePro1,xxSpe);
 
    * --- Dynamic set of current products, NOT only SPE. Use as $ speProCur(spePro)
       alias(speProCur,xxx);
    
    * --- All conceivable time periods (domain set)
      alias(speT,simyy_ybas);
    
    * --- First time period in dynamic model
      alias(speT0,onlyCal);
    
    * --- Current time period in dynamic model
      alias(speTCur,onlyCur);
    
    * --- Final time period in dynamic model
      alias(speTSim,onlyCur);

It is important to distinguish above between sets which are fixed (not dynamic) and are used for symbol declaration and dynamics sets where set membership might change during program execution. Providing non-dynamic sets is necessary to avoid the use of the universal domain * which prevent subsequent domain checking. This seems especially relevant when a module is integrated into a target model. As a consequence, as seen above, there are often two sets for the same dimension. Note again that all sets used in the module are pre-fixed with spe to reduce potential conflicts with symbols in the target model.

### Sparsity control
In order to allow the target model control over the non-empty import markets and the bi-lateral flows to introduce into the equations of and data transformation by the module (for instance, to consider the case that an exporter region does not produce the product), two GAMS macros define dollar conditions introduced in the equations:

**CGEBox**

    * --- this defines the combination of exporter, product, importer in current SPE equations
      $$macro m_combSpe(speRegExp,spePro,speRegImp) [xwFlag(speRegExp,spePro,speRegImp) $ rrComb(speRegExp,speRegImp) $ iIn(spePro)]

    * --- this defines the combination of import regions and product in current SPE equations
      $$macro m_hasSpeImp(speRegImp,spePro)  [ (not p_pmtElas(speRegImp,spePro)) $ xmtFlag(speRegImp,spePro) $ rsNat(speRegImp) $ iIn(spePro) ]

**CAPRI**

    * --- Define the combination of exporter, product, importer in current SPE equations
      $$macro m_combSpe(speRegExp,spePro,speRegImp) [spePro_regImp_regExp(spePro,speRegImp,speRegExp)]

    * --- Define the condition for allowing imports to a region speRegImp of a commodity spePro
      $$macro m_hasSpeImp(speRegImp,spePro)  [xxx(spePro) and sum(speRegExp $ (not sameas(speRegExp,speRegImp)), 
                                                                v_tradeFlows.range(speRegImp,speRegExp,spePro))]


### Implementation of the orthogonality relation
The orthogonality relation states that the variable times the potential slack in the equation must be zero:
 
    * --- spatial arbitrage condition: trade flows can only be non-zero if cif price is equal to import price.
    *      If the "manual" MCP solution method is used (speMultRef), an explicit slack is introduced
      e_xwSpe(speRegExp,spePro,speRegImp,speTCur) $ [ m_combSpe(speRegExp,spePro,speRegImp)
                                                    $ (m_xwSpe_Range(speRegExp,spePro,speRegImp,speTCur) ne 0)
                                                    $ speProCur(spePro)] ..

        m_pmCifPlusTarSpe(speRegExp,spePro,speRegImp,speTCur)
          * p_speCal(speRegExp,spePro,speRegImp,speTCur)

    *     --- if the model is not solved by an MCP solver, allow a slack handled by e_xwSpeSlack
          - xwSpeSlack(speRegExp,spePro,speRegImp,speTCur)  $ (solveType ne MCP)
            =E= m_pmtSpe(speRegImp,spePro,speTCur);


There are two possibilities to solve the complementary slackness conditions technically which can be both realized with the code:

  1. The whole model can be solved as a Mixed Complementarity Problem (MCP). This requires pairing at least equation (4) to the import quantity and the use of a MCP solver in GAMS. This formulation implies for the MCP solver that the LHS can be larger than the RHS if the variable xw reaches its lower bound, here set to zero. The dollar condition “$ (solveType ne MCP) will remove the endogenous variable $xwSpeSlack$ from the equation (see next point). The MCP solver will internally use some modification of the orthogonality relation which fits its solution algorithm. Suitable solvers in GAMS for MCP are stand-alone solvers such as PATH or the conversion solver NLPEC which transfers the MCP model into a NLP. The NLP can then be solved by a NLP solver such as CONOPT4. When NLPEC is used, the coder can control to some degree of how the MCP relations are translated into a CNS or NLP format.

  2. The translation of orthogonality relation into a formulation fitting a CNS or NLP solution format is embedded in the equation system itself and does hence not require a specialized MCP solver. This essentially amounts to enforcing the condition that $xwSpeSlack*m_xwSpe=0$. Here, several solutions are possible. (a) Some fudging function can be used which avoids the problem with the non-strict convexity of the slack times variable equal zero condition. We have opted here for a so-called “multRef” formulation which is also the default in the NLPEC solver. (b) A penalty objective can be added to the model which minimizes the violation of the complementary slackness, i.e. here the endogenous variable $xwSpeSlack$, times the related variable, here xwSpe. A danger with this formulation is that the model technically is changed from a constrained system of equations to a true NLP for which squareness cannot be automatically controlled by GAMS. (c) We also implement a built-in smoothing function that does the same thing as "multRef". GAMS provides several such functions, and we let the user choose which one to try and store this choice in the environment variable %smoothingFunctionSpe%. We now provide the technical details of these three latter options.

The beginning of the complementary slackness condition from spatial arbitrage, $xw * xwSpeSlack = 0$, mostly contains sparsity controls.

        e_xwSpeSlack(speRegExp,spePro,speRegImp,speTCur) $ [m_combSpe(speRegExp,spePro,speRegImp) $ (solveType ne MCP)
                                                           $ (m_xwSpe_Range(speRegExp,spePro,speRegImp,speTCur) ne 0)
                                                           $ speProCur(spePro)] ..

The different solution options are steered by compile-time switches. First comes option (a), Multref. This is a manual implementation of r * s = 0, with fudging term of 1.E-16 ($deltaSpe$) to yield non-zero derivatives at r=0 or s=0 and scaling factor for trade flows. RHS defines the fixed fudging error at the benchmark to maintain the size of the error in simulation.

        $$iftheni.smoothingFunction "%smoothingFunctionSpe%"=="multRef"

          (xwSpeSlack(speRegExp,spePro,speRegImp,speTCur) - deltaSpe)
             *(m_xwSpe(speRegExp,spePro,speRegImp,speTCur)/m_xwSpe_Scale(speRegExp,spePro,speRegImp,speTCur) - deltaSpe)

               =E= sum(spet0,(xwSpeSlack.l(speRegExp,spePro,speRegImp,spet0) - deltaSpe)
                      *(m_xwSpe_L(speRegExp,spePro,speRegImp,spet0)/m_xwSpe_Scale(speRegExp,spePro,speRegImp,speTCur) - deltaSpe));

Next, comes (b) the implementation of a penalty function. Note that this makes the model non-square because of the free speGap variable.

        $$elseifi.smoothingFunction "%smoothingFunctionSpe%"=="penaltyFunction"
    
          (xwSpeSlack(speRegExp,spePro,speRegImp,speTCur) - deltaSpe)
           *(m_xwSpe(speRegExp,spePro,speRegImp,speTCur)/m_xwSpe_Scale(speRegExp,spePro,speRegImp,speTCur) - deltaSpe)
        
          =E= speGap(speRegExp,spePro,speRegImp,speTCur);

The penalty function is the sum of squared complementarity gaps, included in parent model objective to minimize.

          variable spePF "Penalty for violating complementary slackness in SPE";
          equation e_spePF "Penalty function for violations of complementary slackness in SPE";
          e_spePF ..
        
          %spePF% =E= sum((speRegExp,spePro,speRegImp,speTCur) $ [ m_combSpe(speRegExp,spePro,speRegImp)
                                                                 $ (m_xwSpe_Range(speRegExp,spePro,speRegImp,speTCur) ne 0)
                                                                 $ speProCur(spePro)],
       
                     sqr(speGap(speRegExp,spePro,speRegImp,speTCur)));

Finally, we allow the use of built-in smoothing functions for f(r,s) = 0 if r or s is zero RHS defines the fixed fudging error at the benchmark which is removed in the simulation point. The functions are not defined to work well to recover a condition such as f(r,s) = 1.E-5.

        $$else.smoothingFunction

          sum(spet0, %smoothingFunctionSpe%(xwSpeSlack.l(speRegExp,spePro,speRegImp,speT0),
              m_xwSpe_L(speRegExp,spePro,speRegImp,speT0)/m_xwSpe_Scale(speRegExp,spePro,speRegImp,speTCur),muSpe)) $ sum(sameas(spet0,spetCur),1)
               =E= %smoothingFunctionSpe%(xwSpeSlack(speRegExp,spePro,speRegImp,speTCur),
                                        m_xwSpe(speRegExp,spePro,speRegImp,speTCur)/m_xwSpe_Scale(speRegExp,spePro,speRegImp,speTCur),muSpe);

        $$endif.smoothingFunction

_[TJ notes: here the code has changed without testing in CGEBox, and it is not currenty, 2023-11-20, not clear whether this code actually works in CGEBox. Before, the documentation read:
As shown above there are two versions of the equation defining multref. The first one depicts the case where the allowed slack $xwSpeSlack$ is basically zero. It uses equalities only and thus results in a square model. The second one allows for some small “non-orthogonality”, i.e. cases where despite a non-zero trade flow $xwSpe$, some difference in the related delivery price to the average import price are observed, i.e. $xwSpeSlack$ also being non-zero. This second formulation is used in CGEBox during a pre-solve where only one product market is solved at given prices of all others. As seen, the condition is depicted as an inequality to avoid that the solver is forced to exactly generate a slack variable of size $muSpe$. This is technically equivalent of introducing yet an additional slack variable in the system. The model still comprises the same number of variables and (in)equalities but is not a CNS as now inequalities are present. It hence must be solved as a NLP.
The aim is to reduce the infeasibilities in this market to a point where a sub-sequent solve of all markets yields likely a feasible solution without allowing for small infeasibilities in the orthogonality conditions. ]_

### Optional code
The module comprises optional code for a pre-solve for the SPE markets, only (spe_presolve.gms), as used in CGEBox. A generalization of this code is not intended, but it can serve as a starting point to develop such a facility for another target model.

[Go to top of page](#contents)

## Estimations of trade costs
In our attempts to estimate the trade cost function (2), we assumed that the marginal trade cost is a linear, increasing function of trade volume. This functional form was chosen because it was deemed to be the simplest possible form that satisfies the curvature condition for an inner solution of trade flows (marginally increasing trade costs) and is flexible enough to both calibrate to observed trade (by shifting the intercept) and approximate a wide range of trade elasticities (by the slope term). We assumed that marginal trade costs are defined by:

Eq. 5

   $$ trdCostSpe_{rExpSpe,iSpe,rImpSpe,tSpe} = a_{rExpSpe,iSpe,rImpSpe,tSpe} + b_{rExpSpe,iSpe,rImpSpe,tSpe}xwSpe_{rExpSpe,iSpe,rImpSpetSpe} $$

In order to obtain a sufficient number of degrees of freedom for estimation, we had to assume that the trade costs are identical for all country pairs and all years, i.e. $a_{rExpSpe,iSpe,rImpSpe} = a_{iSpe}$ and  $b_{rExpSpe,iSpe,rImpSpe} = b_{iSpe}$. Moreover, we only carry out the estimation for observed trade flows, so that equation (4) holds with equality. Assuming, by homogeneity of products in the SPE model, that the CIF prices are the same for all trade flows to each importer and that FOP prices the same to all export destimations, lets us re-arranginge equations 2-4 to define the following estmating equation:

Eq. 6

  $$ pmCifSpe_{iSpe,rImpSpe,tSpe} - peFobSpe_{rExpSpe,iSpe,tSpe} = a_{iSpe} + b_{iSpe}xwSpe_{rExpSpe,iSpe,rImpSpe,tSpe} + \epsilon_{rImpSpe,iSpe,rExpSpe,tSpe} $$

where $epsilon_{rImpSpe,iSpe,rExpSpe,tSpe}$ is the iid error term and all other variables as defined above.

The data used to estimate the parameters of the SPE model comes from several sources. The data covers 11 food products from the CAPRI database, for the years 2000–2017. See Table 1 for a list of CAPRI products that are included in the estimation.

   * Data on bilateral trade flows (quantities), $xwSpe_{rExpSpe,iSpe,rImpSpe,tSpe}$, is readily available from CAPRI.
   * Production and yield data (used in the IV regressions) are taken from FAOstat. We generate production-weighted yields aggregated to CAPRI product level.
   * Data on the trade unit values (TUVs) both for FOB and CIF prices ($peFobSpe_{rExpSpe,iSpe,tSpe}$) and market prices ($pmCifSpe_{iSpe,rImpSpe,tSpe}$), are taken from CEPII’s Trade Unit Value Database.
   * We merge the datasets using a concordance between FAO, CAPRI and HS product codes.
   * The country codes in CAPRI do not always correspond to Iso codes, so we manually convert some to ISO 3166-1 alpha-2, then merge with the other data using CEPII’s GeoDist country code concordance.
   * The different data sources use different product classification systems. The traded products in CAPRI are aggregates of FAO product groups while the TUV data uses the HS2012 classification system. Hence, CAPRI products are mapped to HS2012 products to be able to find the needed TUV data. As the CAPRI products are aggregates of several HS products, we need to average the TUV data to get suitable values for CAPRI products. In order to get reasonable averages we use trade value shares as weights. Trade values are gathered from BACI.
   * We merge with data on distance between countries and other country-pair-specific controls using CEPII data.
	
The dependent variable is the difference between the FOB and CIF TUV for each bilateral trade flow.
The main independent variable of interest is the traded quantity. The SPE model predicts that b>0. Our null hypothesis is that b=0.
We instrument traded quantity with contemporaneous and lagged production in both the origin and destination countries, following Ferguson and Gars (2020). We use an instrument in order to avoid the problem of reverse causation, whereby higher price gaps between FOB and CIF lead to less trade.
We perform separate regressions for each CAPRI product. In the final specification we first-difference the data, which deals with time series issues of cointegration. First differencing the data subsumes country-pair*year fixed effects. We include a set of year fixed effects to control for changes in the FOB-CIF price gap that is year-specific, which could include annual variation in shipping costs that affects all bilateral trade flows. We cluster the standard errors at the origin country and destination country levels.

#### Table 1: List of CAPRI products included in estimation

CAPRI |   |   |  
-- | -- | -- | --
APPL | FRMI | POTA | TABO
BARL | MAIZ | PULS | TAGR
CITR | OATS | RAPE | TEAS
COCO | OCER | RICE | TEXT
COFF | OCRO | RYEM | TOBA
EGGS | OFRU | SOYA | TOMA
FENI | OVEG | SUNF | WHEA

The results of the estimation of b for each CAPRI product are summarized in Table 2. Estimation was feasible for 24 of the 28 CAPRI products. The sign for the point estimates are positive for 10 cases, none of which are statistically significant. 
One potential reason for the poor results is that economies of scale in international trade could imply that larger traded quantities leads to narrower FOB-CIF spreads. Such a relationship would lead to a negative relationship between trade volumes and variable trade costs.

#### Table 2: Estimation results

CAPRI product | Point estimate | Standard error | t-statistic
-- | -- | -- | --
APPL | -.0018484 | .03031536 | -.0609724
BARL | .00230184 | .00619097 | .3718055
CITR | -.00753768 | .00631784 | -1.193079
COCO | .02278589 | .01991765 | 1.144005
COFF | -.01689779 | .05863389 | -.2881915
EGGS | -.58064429 | .41983026 | -1.383045
FENI | .00031576 | .0005127 | .6158697
FRMI | .30013815 | .28948347 | 1.036806
MAIZ | -.00224085 | .0052673 | -.4254278
OATS | -.02013938 | .02749665 | -.7324303
OCER | -.00029022 | .00397067 | -.0730906
OCRO |   |   |  
OFRU | .01437344 | .0563718 | .2549757
OVEG | -.08258545 | .02699937 | -3.058791
POTA | -.00287541 | .00344988 | -.8334813
PULS | .00029336 | .00615008 | .047701
RAPE | -.00002579 | .00235013 | -.0109723
RICE |   |   |  
RYEM |   |   |  
SOYA | .01261857 |   |  
SUNF | -.09239103 | .06275301 | -1.472296
TABO | .66030636 | .41551684 | 1.589121
TAGR | -.0505731 | .04574602 | -1.105519
TEAS | 4.1322896 | 3.374461 | 1.224578
TEXT | -.0200967 | .0352617 | -.5699299
TOBA | -1.9881695 | 1.8844172 | -1.055058
TOMA | -.12683578 | .11333719 | -1.119101
WHEA | -.00183875 | .00128465 | -1.431319

[Go to top of page](#contents)

## References
Anania, G., 2010. EU Economic Partnership Agreements and WTO negotiations. A quantitative assessment of trade preference granting and erosion in the banana market. _Food Policy, 35(2), pp.140-153_

Britz, W., van der Mensbrugghe, D. (2018): CGEBox: A Flexible, Modular and Extendable Framework for CGE Analysis in GAMS, _Journal of Global Economic Analysis 3(2): 106-176_

Ferguson, Shon and Johan Gars (2020). Measuring the Impact of Agricultural Production Shocks on International Trade Flows. _European Review of Agricultural Economics 47(3), 1094–1132_. [DOI: 10.1093/erae/jbz013](https://doi.org/10.1093/erae/jbz013)

Howitt, R.E., 1995. Positive mathematical programming. _American journal of agricultural economics, 77(2), pp.329-342_

Jansson, T., Heckelei, T. (2009): A new estimator for trade costs and its small sample properties, _Economic Modelling 26: 489-498_

Nolte, S., Buysse, J. and Van Huylenbroeck, G., 2012. Modelling the effects of an abolition of the EU sugar quota on internal prices, production and imports. _European review of agricultural economics, 39(1), pp.75-94_

Takayama, T. and Judge, G.G., 1964. Equilibrium among spatially separated markets: A reformulation. _Econometrica: Journal of the Econometric Society, pp.510-524_

Valin, H., Havlík, P., Forsell, N., Frank, S., Mosnier, A., Peters, D., Hamelinck, C., Spöttle, M. and van den Berg, M., 2013. Description of the GLOBIOM (IIASA) model and comparison with the MIRAGE-BioF (IFPRI) model. _Crops, 8(3.1), p.10_

Wieck, C., Schlüter, S.W. and Britz, W., 2012. Assessment of the impact of avian influenza–related regulatory policies on poultry meat trade and welfare. _The World Economy, 35(8), pp.1037-1052_

## Appendix

#### Table A1. Concordance between HS and CAPRI product codes used in estimation (after merging with TUV and BACI data)

hs | capri | hs | capri | hs | capri | hs | capri
-- | -- | -- | -- | -- | -- | -- | --
80810 | APPL | 80590 | CITR | 40390 | FRMI | 80440 | OFRU
81330 | APPL | 80540 | CITR | 40410 | FRMI | 80450 | OFRU
190190 | BARL | 200911 | CITR | 170290 | HFCS | 80720 | OFRU
110710 | BARL | 40299 | COCM | 170260 | HFCS | 80940 | OFRU
110720 | BARL | 40291 | COCM | 10511 | ICHI | 81010 | OFRU
110419 | BARL | 180620 | COCO | 10599 | ICHI | 81020 | OFRU
230240 | BARL | 180631 | COCO | 10410 | ILAM | 81090 | OFRU
20220 | BEEF | 180690 | COCO | 10420 | ILAM | 200791 | OFRU
20230 | BEEF | 180632 | COCO | 10310 | IPIG | 200899 | OFRU
160250 | BEEF | 180610 | COCO | 10391 | IPIG | 200990 | OFRU
20130 | BEEF | 180500 | COCO | 10392 | IPIG | 80420 | OFRU
21020 | BEEF | 180100 | COCO | 110220 | MAIZ | 200710 | OFRU
20120 | BEEF | 180320 | COCO | 100590 | MAIZ | 200190 | OFRU
160210 | BEEF | 180310 | COCO | 110313 | MAIZ | 200600 | OFRU
20210 | BEEF | 90121 | COFF | 100510 | MAIZ | 200820 | OFRU
160300 | BEEF | 210130 | COFF | 230210 | MAIZ | 81350 | OFRU
20110 | BEEF | 90111 | COFF | 230310 | MAIZ | 200819 | OFRU
220720 | BIOE | 90122 | COFF | 170390 | MOLA | 81190 | OFRU
220710 | BIOE | 90112 | COFF | 170310 | MOLA | 80290 | OFRU
350190 | CASE | 40120 | CREM | 110412 | OATS | 81040 | OFRU
350110 | CASE | 230330 | DDGS | 110422 | OATS | 80212 | OFRU
10290 | CATT | 40819 | EGGS | 100890 | OCER | 80232 | OFRU
40690 | CHES | 40899 | EGGS | 110319 | OCER | 200860 | OFRU
40610 | CHES | 40811 | EGGS | 110423 | OCER | 80410 | OFRU
40620 | CHES | 40891 | EGGS | 110429 | OCER | 81320 | OFRU
40630 | CHES | 71490 | FENI | 100830 | OCER | 81340 | OFRU
40640 | CHES | 71410 | FENI | 100810 | OCER | 200880 | OFRU
80510 | CITR | 71420 | FENI | 81110 | OFRU | 81310 | OFRU
80520 | CITR | 40110 | FRMI | 200799 | OFRU | 200830 | OFRU
200919 | CITR | 40310 | FRMI | 80430 | OFRU | 80211 | OFRU
80930 | OFRU | 230620 | OTHC | 200310 | OVEG | 71021 | OVEG
200870 | OFRU | 230610 | OTHC | 70310 | OVEG | 71029 | OVEG
200891 | OFRU | 230660 | OTHC | 70320 | OVEG | 70390 | OVEG
81120 | OFRU | 230650 | OTHC | 70490 | OVEG | 71030 | OVEG
81290 | OFRU | 230500 | OTHC | 70610 | OVEG | 200560 | OVEG
200840 | OFRU | 151790 | OTHO | 70410 | OVEG | 70420 | OVEG
80231 | OFRU | 151529 | OTHO | 70511 | OVEG | 70890 | OVEG
110630 | OFRU | 151710 | OTHO | 70519 | OVEG | 70529 | OVEG
200850 | OFRU | 151319 | OTHO | 70700 | OVEG | 70521 | OVEG
80222 | OFRU | 151590 | OTHO | 70820 | OVEG | 71140 | OVEG
80221 | OFRU | 151530 | OTHO | 70951 | OVEG | 121292 | OVEG
80910 | OFRU | 151519 | OTHO | 70960 | OVEG | 151190 | PLMO
81030 | OFRU | 151620 | OTHO | 70810 | OVEG | 151110 | PLMO
81400 | OFRU | 150890 | OTHO | 70970 | OVEG | 151329 | PLMO
81210 | OFRU | 151311 | OTHO | 70690 | OVEG | 151321 | PLMO
150910 | OLIO | 151800 | OTHO | 200540 | OVEG | 152200 | PLMO
150990 | OLIO | 151550 | OTHO | 200559 | OVEG | 160100 | PORK
151000 | OLIO | 151211 | OTHO | 71022 | OVEG | 20329 | PORK
200811 | OOIL | 180400 | OTHO | 71290 | OVEG | 20322 | PORK
120740 | OOIL | 151521 | OTHO | 200110 | OVEG | 21019 | PORK
120799 | OOIL | 151229 | OTHO | 200510 | OVEG | 160249 | PORK
120999 | OOIL | 151610 | OTHO | 200520 | OVEG | 21012 | PORK
120400 | OOIL | 151511 | OTHO | 70920 | OVEG | 160241 | PORK
120810 | OOIL | 151221 | OTHO | 200551 | OVEG | 21011 | PORK
120760 | OOIL | 150810 | OTHO | 71220 | OVEG | 20321 | PORK
120890 | OOIL | 200410 | OVEG | 70940 | OVEG | 20311 | PORK
120791 | OOIL | 71090 | OVEG | 71040 | OVEG | 20312 | PORK
120730 | OOIL | 71080 | OVEG | 71190 | OVEG | 20319 | PORK
120300 | OOIL | 200490 | OVEG | 121299 | OVEG | 160242 | PORK
230690 | OTHC | 200580 | OVEG | 70930 | OVEG | 70190 | POTA
71010 | POTA | 20442 | SGMT | 80620 | TAGR | 220410 | TWIN
190300 | POTA | 20443 | SGMT | 80610 | TAGR | 220421 | TWIN
70110 | POTA | 20450 | SGMT | 220430 | TAGR | 220429 | TWIN
110510 | POTA | 20422 | SGMT | 210120 | TEAS | 220510 | TWIN
110520 | POTA | 20410 | SGMT | 90230 | TEAS | 220590 | TWIN
160220 | POUM | 20441 | SGMT | 90240 | TEAS | 110100 | WHEA
160239 | POUM | 20430 | SGMT | 90210 | TEAS | 190219 | WHEA
20742 | POUM | 20423 | SGMT | 90220 | TEAS | 190540 | WHEA
160231 | POUM | 20421 | SGMT | 90300 | TEAS | 190590 | WHEA
20741 | POUM | 40210 | SMIP | 520100 | TEXT | 190490 | WHEA
121490 | PULS | 210310 | SOYA | 530130 | TEXT | 190120 | WHEA
71310 | PULS | 210390 | SOYA | 530310 | TEXT | 190410 | WHEA
71340 | PULS | 210610 | SOYA | 530390 | TEXT | 190211 | WHEA
71390 | PULS | 230400 | SOYC | 530129 | TEXT | 190510 | WHEA
71333 | PULS | 150790 | SOYO | 530110 | TEXT | 190520 | WHEA
71339 | PULS | 150710 | SOYO | 530121 | TEXT | 110311 | WHEA
71320 | PULS | 110813 | STAR | 530290 | TEXT | 110900 | WHEA
71332 | PULS | 170199 | SUGA | 530210 | TEXT | 230230 | WHEA
120929 | PULS | 170490 | SUGA | 240220 | TOBA | 110430 | WHEA
71331 | PULS | 170191 | SUGA | 240210 | TOBA | 40221 | WMIO
110610 | PULS | 170112 | SUGA | 240290 | TOBA | 40229 | WMIO
230250 | PULS | 170410 | SUGA | 240399 | TOBA |   |  
71350 | PULS | 170230 | SUGA | 240120 | TOBA |   |  
210330 | RAPE | 170220 | SUGA | 240130 | TOBA |   |  
120750 | RAPE | 170240 | SUGA | 240110 | TOBA |   |  
100630 | RICE | 230630 | SUNC | 240391 | TOBA |   |  
110290 | RICE | 120600 | SUNF | 70200 | TOMA |   |  
100640 | RICE | 151219 | SUNO | 200210 | TOMA |   |  
100610 | RICE | 200570 | TABO | 200290 | TOMA |   |  
100620 | RICE | 71120 | TABO | 200950 | TOMA |   |  


![BATModel_EUAcknowledgement](https://github.com/BATModules/BATModules/blob/main/images/BATModel_EUAcknowledgement_bottom.png)