![BATModel_logoroundsmall](https://github.com/BATModules/BATModules/blob/main/images/BATModel_logo_round_small.png)

# A Spatial Price Equilibrium (SPE) trade module
Wolfgang Britz and Torbjörn Jansson

UNDER DEVELOPMENT, PLEASE HAVE PATIENCE... /TJ

## Preface
This document provides a documentation of the Spatial Price Equilibrium module which transfers the conceptual and methodological developments from Task T2.2 by UBO and Task 2.3 by SLU into a BATMODEL module realized in GAMS. The module was tested both with CGEBox (Britz and Van der Mensbrugghe 2018) as a GTAP based Computable General Equilibrium (CGE) and the Partial Equilibrium (PE) model CAPRI (ref) for agro-food markets. As this is the first draft of a module documentation and the first module implementation in Task T7.2 of BATMODEL, it is rather detailed with regard to the technical implementation.

In the following text, a target model denotes the existing PE or CGE model into which a BATMODEL module shall be integrated. The development process in BATMODEL ensures that the implementation of each module in at least two target models is tested. The first one is the PE or CGE model where a related modelling team is involved in the conventional, methodological and technical work in one for the working packages 1-6 underlying the module, the second and further ones were agreed during the proposal writing and documented in the DOW. It is generally ensured that not all tested target models use the same Algebraic Modelling Language (GAMS or GEMPACK).

This module is hence to some degree an exception as Task 2.2 and Task 2.3 both develop a solution around the same methodological core, but matching either the implementation in a PE or CGE. This provides a kind of natural test ground for the test of a modular implementation.

## Objectives
The objective of the BATMODEL SPE Module is to depict the composition of bi-lateral import shares for a product as a cost minimization problem under the assumption of homogenous products (i.e. no quality differentiation according to the origin). The resulting spatial arbitrage conditions of the Kuhn-Tucker-Type are at the core of the so-called Takayama-Judge type of trade models (Takayama and Judge 1964). The spatial arbitrage solution has two advantages over the usual Armington implementation based on Constant-Elasticity-of-Substitution functions. First, as it implies a homogenous product quality of all imported quantities independent from where they stem, adding up of the individual bi-lateral import quantities to total imports is guaranteed, in opposite to the non-linear utility or production possibility CES aggregator. Second, and even more important, it allows for emerging and vanishing trade flows.

This solution is not very frequent in PE and CGE work, for three main reasons. First, if no explicit welfare maximization over a set of (in)equalities is performed, it leads to a not strictly-convex set of FOC equations which renders its solution numerically challenging. Second, its calibration to given observation on bi-lateral trade is challenging as it excludes, for instance, counter trade, while the FOC conditions are regularly violated for observed data. Third, important data such as on trade cost and protection level are missing for unobserved flows and must be derived (respectively assumed) if the possibility of emerging trade flows shall be used.

Anania 2010 developed a single market model for Bananas based on spatial arbitrage. Nolte et al. 2012 depicted in detail the EU sugar market with its A,B, and C sugar production and related quota regimes in a SPE model. Similarly, Wieck et al. 2012 analysed regulatory policies related to avian influenca in a single market SPE model, with a methodological focus of calibrating the model to observed trade flows. Related to this, Jansson and Heckelei 2009 propose a trade cost estimator.

The sole larger scale agro-food modelling system in the European research community using the spatial arbitrage condition embedded in the SPE framework is GLOBIOM (Valin et al. 2013). Similar to what is proposed in here and inspired by Positive Mathematical Programming (Howitt 1995), GLOBIOM let per unit transport costs increase in traded quantities.

## Mathematical description
Let $rImpSpe$  denote importer and $rExpSpe$ exporter regions, $iSpe$ the product and $tSpe$ the solved time point. $xmtSpe$ denotes the total (given) import quantity and $xwSpe$ a vector of (potential) bilateral import quantities.
Product homogeneity implies adding up from bi-lateral import flows on the RHS to total import quantity on the LHS:

$$ xmtSpe_{rImpSpe,iSpe,tSpe} = \sum_{rExpSpe} xwSpe_{rExpSpe,iSpe,rImpSpetSpe} $$


Note again that some of the trade flows $xwSpe$ might be zero in the final solution.


![BATModel_EUAcknowledgement](https://github.com/BATModules/BATModules/blob/main/images/BATModel_EUAcknowledgement_bottom.png)