# **Global Value Chains module**

*Modular enhancement of trade analysis with simulation models in GAMS or
GEMPACK developed by David Cui (Wageningen Economic Research)*

## Objective

The purpose of creating this module is to enable a flexible switch
between the GTAP-GVC model and the standard GTAP model. With a
switchable module, modellers can attach this module to other GTAP-based
CGE models (e.g., MAGNET) and use this module to gain insights into the
results at the MRIO level and compare these results with the results
derived from the standard version.

## Key features of the module

The GTAPv7-GVC module is created based on the GTAPv7-MRIO model. For
details of this model, please refer to: Corong, E. (2020). The GTAPv7
Multi-Region Input Output (MRIO) model.

A key feature of this module is an introduction of a parameter used to
control the switch between the standard GTAP version and the GVC
version. If the parametric value is set to 1, the GVC module is
activated; if the parametric value is set to 0, the module will be
switched off and thus the model is switched to the standard GTAP
version. The statements for creating this parameter are coded as
follows:

Coefficient (parameter) GVC_ACT #= 0/1 to de/activate the GVC module#;

Formula(initial) GVC_ACT = 0;

Read GVC_ACT from file GTAPPARM header "MRIO";

This parameter affects two newly introduced region sets. These two
region sets are introduced to distinguish coefficients, formulas,
variables, and equations used in the GVC module from those used in the
standard model. For example, the import demand exists in two different
ways in the standard version versus in the GVC module. Depending on
research needs, we may use the two region sets to activate one version
and deactivate the other. The two region sets are defined respectively
as

Set GVC_REG #Regions with GVC module switched on# = (all,r,REG: GVC_ACT
= 1);

Set GVC0REG #Regions with GVC module switched off# = REG - GVC_REG;

The following model code related to the GVC module can be divided into
two parts. The first part mainly deals with coefficients used both in
the standard model and in the GVC module but these coefficients have
different formulas when used in the two different model versions. In
this case, the statements for these coefficients become inseparable and
thus should be put together in the model core with the module switch
controlled by the activation parameter or a region set. The second part
of the code deals with statements that are separable between the two
model versions as these statements are used either in the standard model
or in the GVC module. The statements related to the GVC module can thus
be put together as a real/physical module and placed at the end of the
TABLO file or in a separate TABLO file. The second part can also be
detached from the model core if the GVC module is switched off. The
following documentation is structured to address these two
parts.

### 1. Inseparable statements placed in model core

One important feature of the GVC model is introducing import price and
quantity by agent. The agents defined in the model include different
sectors as well as household, government, and investor. In the GVC
module, activation of import prices and quantities defined at the MRIO
level is controlled by the region set as defined above.

Variable
(orig_level=1.0)(all,c,COMM)(all,aa,AGENTS)(all,s,REG)(all,d,GVC_REG)

pamds(c,aa,s,d) \# basic price of import c from s for use by agent aa in
d #;

Variable
!(orig_level=VMAC)!(all,c,COMM)(all,aa,AGENTS)(all,s,REG)(all,d,GVC_REG)

qamds(c,aa,s,d) \# quantity of import c from s for use by agent aa in d
#;

The two variables are used to update the two coefficients also defined
at the MRIO level. Thus, the activation of these two update statements is
also controlled by the same region set.

Update (all,c,COMM)(all,aa,AGENTS)(all,s,GVC_REG)(all,d,GVC_REG)

VMAC(c,aa,s,d) = pcif(c,s,d) \* qamds(c,aa,s,d);

Update (all,c,COMM)(all,aa,AGENTS)(all,s,GVC_REG)(all,d,GVC_REG)

VMAB(c,aa,s,d) = pamds(c,aa,s,d) \* qamds(c,aa,s,d);

where VMAC stands for import flows by source and agent, at cif prices,
and VMAB stands for import flows by source and agent, at basic prices.
Since VMAB is agent-specific, this enables us to distinguish expenditure
on imports by agent in the module while this expenditure remains an
aggregate for all agents in the standard version.

For each agent, we make a flexible representation of import flows to be
switchable between the standard model and the GVC version, with the
switch controlled by the module activation parameter. For firms
expenditure, the import flows switchable between the standard model and
the GVC module are stated in the way where VMFB1 represents import flows
in the standard model while VMFB2 represents import flows in the GVC
module. Likewise, for government expenditure, the import flows
switchable between the standard model and the GVC module are stated in
the way where VMGB1 represents import flows in the standard model while
VMGB2 represents import flows in the GVC module; For private household
expenditure, the import flows switchable between the standard model and
the GVC module are stated in the way where VMPB1 represents import flows
in the standard model while VMPB2 represents import flows in the GVC
module; For investment expenditure, the import flows switchable between
the standard model and the GVC module are stated in the way where VMIB1
represents import flows in the standard model while VMIB2 represents
import flows in the GVC module.

Similar flexible representations to switch between the standard model
and the GVC version are also applied to the calculation of aggregate
trade flows in CIF prices and import market prices and to the
calculation of import tariff revenue. For trade flows in CIF prices, the
flexible representation is stated in the way where VCIF1 represents the
trade flows defined in the standard model while VCIF2 represents trade
flows defined in the GVC module; For trade flows in import market
prices, the flexible representation is stated in the way where VMSB1
represents the trade flows defined in the standard model while VMSB2
represents trade flows defined in the GVC module. For import tariff
revenue, the flexible representation is stated in the way where MTAX1
represents the trade flows defined in the standard model while MTAX2
represents trade flows defined in the GVC module.

### 2. Separable statements placed respectively in model core and in the GVC module

In addition to the above flexible representations made towards
coefficients and formulas that are used in the standard model as well as
in the GVC module, a physical module containing coefficients, formulas,
variables and equations available only in the GVC module is created.
Since these statements are not used anywhere in the standard model, they
can be put together as a physical module and placed at the end of the
TABLO file or in a separate TABLO file. This module can thus be viewed
as a real (physical) module that is detachable to the other part of the
model if the GVC module is switched off.

It is worth noting that a number of coefficients, formulas, variables and
equations included in the physical module may have their counterparts
used in the standard model. Since these coefficients, formulas, variables
and equations and their counterparts are expressed in separate
statements rather than in the same statement as shown above, these
statements can thus be put in different places with those used only in
the standard model staying in the standard model and those used only in
the GVC module being moved to the module area.

2.1 Technical change

The first group of such statements are agent-specific technical change
variables and equations which are applied only in the GVC module and
defined over the GVC_REG set. These statements are moved to the physical
module according to the above-mentioned rule.

2.2 Price and quantity of imports

The agent-specific import price and quantity are also defined over
GVC_REG and placed in the module as they are exclusively used in the GVC
module.

2.3 The Armington elasticity, regional demand and aggregate price

The Armington elasticity of substitution for region sources is used both
in the standard version and in the GVC module. Therefore, agent-specific
coefficient ESUBM2 is added to represent the Armington elasticity in the
GVC module while the original elasticity of substitution ESUBM remains
unchanged and being used in the standard model. Accordingly, ESUBM2 is
moved to the module area while ESUBM stays in the model core.

Likewise, regional demand has two versions, with the one not
agent-specific used in the standard version and the other agent-specific
used in the GVC module. The non-agent-specific version of regional
demand is defined over GVC0REG and remains in the model core while the
agent-specific version is defined over GVC_REG and placed in the module
area.

The non-agent-specific price for aggregate imports is a counterpart in
the standard model of the above agent-specific price pamd. This
non-agent-specific version is used only in the standard model and
defined over GVC0REG.

2.4 Price links accounting for tax markups

The tariff-inclusive price of imports also has two versions. The one
used only in the standard version is defined over GVC0REG and remains in
the model core while the other one used only in the GVC module consists
of two equations and their associated variables and coefficients and all
these are defined over GVC_REG and placed in the module area.

Next, the basic price of imports is linked to agent prices plus an
agent-specific tax markup. These links have both a standard version and
a GVC version, with the standard version placed in the model core and
the GVC version placed in the module area. For firms, the link of the
basic price with firms price in the standard version is defined over
GVC0REG and in the GVC version is defined over GVC_REG. For private
households, the link of the basic price with private consumption price
in the standard version is defined over GVC0REG and in the GVC version
is defined over GVC_REG. For governments, the link of the basic price
with government consumption price in the standard version is defined
over GVC0REG and in the GVC version is defined over GVC_REG. For
investors, the link of the basic price with investment consumption price
in the standard version is defined over GVC0REG and in the GVC version
is defined over GVC_REG.

2.5 Tax payments in regional income

The change in import prices from non-agent-specific to agent-specific
affects the associated tax payments. As such, changes in these tax
payments also need to be prepared in two different versions with the
standard version placed in the model core and the GVC version placed in
the module area. Changes in tax payments from intermediate goods are
defined over GVC0REG in the standard version; in the corresponding GVC
version, these tax payments are defined over GVC_REG. Changes in tax
payments from private consumption are defined over GVC0REG in the
standard version; in the corresponding GVC version, these tax payments
are defined over GVC_REG. Changes in tax payments from government
consumption are defined over GVC0REG in the standard version; in the
corresponding GVC version, these tax payments are defined over GVC_REG.
Changes in tax payments from investment are defined over GVC0REG in the
standard version; in the corresponding GVC version, these tax payments
are defined over GVC_REG. Changes in tax payments from import tariffs
are defined over GVC0REG in the standard version; in the corresponding
GVC version, these tax payments are defined over GVC_REG.

2.6 Equivalent variation

The change to agent-specific trade flows also affects the calculation of
equivalent variation where agent-specific quantity change and technical
change will have two different versions. Again, the standard version is
defined over GVC0REG and placed in the model core whereas the GVC
version is defined over GVC_REG and placed in the module area.

2.7 GDP

Finally, the change to agent-specific trade flows also makes its way
into GDP calculations, both on the expenditure side and on the income
side. The standard version of GDP changes is defined over GVC0REG and
placed in the model core while the GVC version of GDP changes is defined
over GVC_REG and placed in the module area.

## Module sets, coefficients, and variables

Note: all newly added GVC module sets, coefficients, and variables are
prefixed with "GVC\_" while the existing GTAP sets, coefficients, and
variables keep their original names.

*Table: GTAP sets and newly added GVC module sets*

| Index     | Description               | GAMS | GEMPACK |
|-----------|---------------------------|------|---------|
| *c*       | Commodities               |      | COMM    |
| *a*       | Activities                |      | ACTS    |
| aa        | Agents                    |      | AGENTS  |
| *r, s, d* | Regions                   |      | REG     |
| *s,d*     | Regions in standard model |      | GVC0REG |
| *s,d*     | Regions in GVC module     |      | GVC_REG |

*Table: Modified existing GTAP coefficients and newly added GVC module
coefficients*

| Index           | Description                                               | GAMS | GEMPACK            |
|----------------|------------------------|----------------|----------------|
| VMAC(c,aa,s,d)  | import flows by source and agent, at cif prices           |      | VMAC(c,aa,s,d)     |
| VMAB(c,aa,s,d)  | import flows by source and agent, at basic prices         |      | VMAB(c,aa,s,d)     |
| VMFB(c,a,r)     | expenditure on imported c by act. a in r at basic prices  |      | VMFB(c,a,r)        |
| VMFB1(c,a,r)    | expenditure on imported c by act. a in r at basic prices  |      | GVC_VMFB1(c,a,r)   |
| VMFB2(c,a,r)    | expenditure on imported c by act. a in r at basic prices  |      | GVC_VMFB2(c,a,r)   |
| VMGB(c,r)       | government expenditure on imported c in r at basic prices |      | VMGB(c,r)          |
| VMGB1(c,r)      | government expenditure on imported c in r at basic prices |      | GVC_VMGB1(c,r)     |
| VMGB2(c,r)      | government expenditure on imported c in r at basic prices |      | GVC_VMGB2(c,r)     |
| VMPB(c,r)       | private hhld expenditure on imp. c in r at basic prices   |      | VMPB(c,r)          |
| VMPB1(c,r)      | private hhld expenditure on imp. c in r at basic prices   |      | GVC_VMPB1(c,r)     |
| VMPB2(c,r)      | private hhld expenditure on imp. c in r at basic prices   |      | GVC_VMPB2(c,r)     |
| VMIB(c,r)       | investment expenditure on imported c in r at basic prices |      | VMIB(c,r)          |
| VMIB1(c,r)      | investment expenditure on imported c in r at basic prices |      | GVC_VMIB1(c,r)     |
| VMIB2(c,r)      | investment expenditure on imported c in r at basic prices |      | GVC_VMIB2(c,r)     |
| VCIF(c,s,d)     | value of imports of c from s to d at CIF prices           |      | VCIF(c,s,d)        |
| VCIF1(c,s,d)    | value of imports of c from s to d at CIF prices           |      | GVC_VCIF1(c,s,d)   |
| VCIF2(c,s,d)    | value of imports of c from s to d at CIF prices           |      | GVC_VCIF2(c,s,d)   |
| VMSB(c,s,d)     | value of imports of c from s to d at dom. (basic) prices  |      | VMSB(c,s,d)        |
| VMSB1(c,s,d)    | value of imports of c from s to d at dom. (basic) prices  |      | GVC_VMSB1(c,s,d)   |
| VMSB2(c,s,d)    | value of imports of c from s to d at dom. (basic) prices  |      | GVC_VMSB1(c,s,d)   |
| MATAX(c,aa,s,d) | agent-spec. import tariff revevenue on c from s to d      |      | MATAX(c,aa,s,d)    |
| MTAX(c,s,d)     | tax rev from imports of c from source s to destination d  |      | MTAX(c,s,d)        |
| MTAX1(c,s,d)    | tax rev from imports of c from source s to destination d  |      | GVC_MTAX1(c,s,d)   |
| MTAX2(c,s,d)    | tax rev from imports of c from source s to destination d  |      | GVC_MTAX2(c,s,d)   |
| ESUBM2(c,aa,r)  | region-specific elast. of sub. among imports c by agent   |      | GVC_ESUBM2(c,aa,r) |

*Table: Modified GTAP variables*

| Index                  | Description                                                                   | GAMS | GEMPACK                |
|-----------------|-----------------------|-----------------|-----------------|
| pamds(c,aa,s,d)        | basic price of import c from s for use by agent aa in d                       |      | pamds(c,aa,s,d)        |
| qamds(c,aa,s,d)        | quantity of import c from s for use by agent aa in d                          |      | qamds(c,aa,s,d)        |
| amsall(c,aa,s,d)       | commodity c augmenting tech change from s to d, by agent                      |      | amsall(c,aa,s,d)       |
| amsa(c,aa,s,d)         | commodity c augmenting tech change from s to d, by agent                      |      | amsa(c,aa,s,d)         |
| pamd(c,aa,d)           | agent-specific basic (tariff-incl) import prices in d                         |      | pamd(c,aa,d)           |
| qamd(c,aa,d)           | agent-specific import quantity: basic price weights                           |      | qamd(c,aa,d)           |
| tmsa(c,aa,s,d)         | agent-spec. power of import tariff on c from s to d                           |      | tmsa(c,aa,s,d)         |
| CNTqamds(c,aa,s,d)     | contribution to EV of changes in imports of c from SRCE s to DEST d by agents |      | CNTqamds(c,aa,s,d)     |
| CNTtech_amsa(c,aa,s,d) | cont. to EV of bilateral import augmenting tech change for COMM c by agent    |      | CNTtech_amsa(c,aa,s,d) |

## Reference

Corong, E. (2020). The GTAPv7 Multi Region Input Output (MRIO) model.
