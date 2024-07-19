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
Multi Region Input Output (MRIO) model.

### 1. Module switch with parameter setting

A key feature of this module is an introduction of a parameter used to
control the switch between the standard GTAP version and the GVC
version. If the parametric value is set to 1, the GVC module is
activated; if the parametric value is set to 0, the module will be
switched off and thus the model is reverted to the standard GTAP
version. The statements for this switch control are coded as follows:

Coefficient (parameter) GVC_ACT #= 0/1 to de/activate the GVC module#;

Formula(initial) GVC_ACT = 0;

Read GVC_ACT from file GTAPPARM header "MRIO";

This parameter affects two newly introduced region sets. These two
region sets are introduced to distinguish coefficients, formulas,
variables and equations used in the GVC module from those used in the
standard model. Depending on research needs, we may use the two region
sets to activate one version and deactivate the other. The two region
sets are defined respectively as

Set GVCREG #Regions with GVC module switched on# = (all,r,REG: GVC_ACT =
1);

Set NGVCREG #Regions with GVC module switched off# = REG - GVCREG;

### 2. Modified update statements for import flows coefficients

In GTAPv7-MRIO, import flows coeffcients are updated via formulas, as
follows:

Formula (all,c,COMM)(all,a,ACTS)(all,r,REG) VMFB(c,a,r) = sum{s,REG,
VMAB(c,a,s,r)};

Formula (all,c,COMM)(all,r,REG) VMGB(c,r) = sum{s,REG,
VMAB(c,"govt",s,r)};

Formula (all,c,COMM)(all,r,REG) VMPB(c,r) = sum{s,REG,
VMAB(c,"hhld",s,r)};

Formula (all,c,COMM)(all,r,REG) VMIB(c,r) = sum{s,REG,
VMAB(c,"invt",s,r)};

Formula (all,c,COMM)(all,s,REG)(all,d,REG) VCIF(c,s,d) = sum{aa,AGENTS,
VMAC(c,aa,s,d)}

Formula (all,c,COMM)(all,s,REG)(all,d,REG) VMSB(c,s,d) = sum{aa,AGENTS,
VMAB(c,aa,s,d)};

Formula (all,c,COMM)(all,s,REG)(all,d,REG) MTAX(c,s,d) = sum{aa,AGENTS,
MATAX(c,aa,s,d)};

To facilitate modularity and updating, the above formulas are replaced
with the corresponding update statements. For imports by agent, the new
update statements are coded as follows, where the update statements in
the standard GTAP model and in the GVC module are distinguished with
different region sets.

Update (all,c,COMM)(all,a,ACTS)(all,r,NGVCREG) VMFB(c,a,r) = pms(c,r) \*
qfm(c,a,r);

Update (all,c,COMM)(all,a,ACTS)(all,r,GVCREG)
VMFB(c,a,r) = pamd(c,a,r) \* qamd(c,a,r);

Update (all,c,COMM)(all,r,NGVCREG) VMGB(c,r) = pms(c,r) \* qgm(c,r);

Update (all,c,COMM)(all,r,GVCREG)
VMGB(c,r) = pamd(c,"govt",r) \* qamd(c,"govt",r);

Update (all,c,COMM)(all,r,NGVCREG) VMPB(c,r)= pms(c,r) \* qpm(c,r);

Update (all,c,COMM)(all,r,GVCREG)
VMPB(c,r) = pamd(c,"hhld",r) \* qamd(c,"hhld",r);

Update (all,c,COMM)(all,r,NGVCREG) VMIB(c,r) = pms(c,r) \* qim(c,r);

Update (all,c,COMM)(all,r,GVCREG)
VMIB(c,r) = pamd(c,"invt",r) \* qamd(c,"invt",r);

Since VMAC is updated with the price variable, pcif, and the quantity
variable, qxs, which is aggregated from qamds using the VMAC weights,
this enables us to use the following single update statement for VCIF
both in the standard model and in the GVC module.

Update (all,c,COMM)(all,s,REG)(all,d,REG) VCIF(c,s,d) = pcif(c,s,d) \*
qxs(c,s,d);

The update statements for VMSB in the standard model and in the GVC
module are respectively:

Update (all,c,COMM)(all,s,REG)(all,d,NGVCREG) VMSB(c,s,d) = pmds(c,s,d)
\* qxs(c,s,d);

Update (all,c,COMM)(all,s,REG)(all,d,GVCREG)
VMSB(c,s,d) = pmds(c,s,d)\*qxs2(c,s,d);

where the variable, qx2, is aggregated from qamds using the VMAB
weights, as shown below:

Coefficient (all,c,COMM)(all,aa,AGENTS)(all,s,REG)(all,d,REG)\
VMABSHR(c,aa,s,d) # share in total imports by agent, basic price weights
#;\
Formula (all,c,COMM)(all,aa,AGENTS)(all,s,REG)(all,d,REG)\
VMABSHR(c,aa,s,d) = VMAB(c,aa,s,d) / VMSB(c,s,d);

Equation E_qxs2B \# regional demand for disaggregated imported
commodities by source \#\
(all,c,COMM)(all,s,REG)(all,d,GVCREG)\
qxs2(c,s,d) = sum{aa,AGENTS, VMABSHR(c,aa,s,d) \* qamds(c,aa,s,d)};

Taking into account the consistency between VMSB and VMAB and the
consistency between VCIF and VMAC, a single update statement can thus be
written for MTAX as

Formula (all,c,COMM)(all,s,REG)(all,d,REG) MTAX(c,s,d) = VMSB(c,s,d) -
VCIF(c,s,d);

With the above modified update statements, all the update statements for
import flows coefficients defined over GVCREG can be placed in the GVC
module, thus making the module fully detachable from the core model.
Another benefit from these modifications is that these coefficients can
get updated automatically in the update.har files.

### 3. Equations defined separately in the model core and in the module

While several variables and equations are used exclusively in the GVC
model, a number of other equations are used both in the GVC model and in
the standard GTAP model, although these equations are presented
differently in the two versions. The defined region sets, NGVCREG and
GVCREG, are used to de/activate these equations in different model
versions.

3.1 Technical change

Agent-specific technical change variables and equations are applied only
in the GVC module and defined over the GVCREG set. These statements are
moved to the module according to the above-mentioned rule.

3.2 Price and quantity of imports

The agent-specific import price and quantity are also defined over
GVCREG and placed in the module as they are exclusively used in the GVC
module.

3.3 The Armington elasticity, regional demand and aggregate price

The Armington elasticity of substitution for region sources is used both
in the standard version and in the GVC module. Therefore, agent-specific
coefficient ESUBM2 is added to represent the Armington elasticity in the
GVC module while the original elasticity of substitution ESUBM remains
unchanged and used in the standard model. Accordingly, ESUBM2 is moved
to the module while ESUBM stays in the model core.

Likewise, regional demand has two versions, with the one not
agent-specific used in the standard version and the other agent-specific
used in the GVC module. The non-agent-specific version of regional
demand is defined over NGVCREG and remains in the model core while the
agent-specific version is defined over GVCREG and placed in the module.

The non-agent-specific price for aggregate imports is a counterpart in
the standard model of the above agent-specific price pamd. This
non-agent-specific version is used only in the standard model and
defined over NGVCREG.

3.4 Price links accounting for tax markups

The tariff-inclusive price of imports also has two versions. The one
used only in the standard version is defined over NGVCREG and remains in
the model core while the other one used only in the GVC module consists
of two equations and their associated variables and coefficients and all
these are defined over GVCREG and placed in the module.

Next, the basic price of imports is linked to agent prices plus an
agent-specific tax markup. These links have both a standard version and
a GVC version, with the standard version defined over NGVCREG and placed
in the model core, and the GVC version defined over GVCREG and placed in
the module. This separation for price links is applied to all the
economic agents including firms, private households, governments, and
investors.

3.5 Tax payments in regional income

The change in import prices from non-agent-specific in the standard
version to agent-specific in the GVC version affects the associated tax
payments. As such, changes in these tax payments also need to be
prepared in two different versions with the standard version defined
over NGVCREG and placed in the model core, and the GVC version defined
over GVCREG and placed in the module. These separate definitions are
applied to intermediate inputs, private consumption, government
consumption, investment, and import tariffs.

3.6 Equivalent variation

The change to agent-specific trade flows also affects the calculation of
equivalent variation where agent-specific quantity change and technical
change will have two different versions. Again, the standard version is
defined over NGVCREG and placed in the model core whereas the GVC
version is defined over GVCREG and placed in the module.

3.7 GDP

Finally, the change to agent-specific trade flows also makes its way
into GDP calculations, both on the expenditure side and on the income
side. The standard version of GDP changes is defined over NGVCREG and
placed in the model core while the GVC version of GDP changes is defined
over GVCREG and placed in the module.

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
| *s,d*     | Regions in standard model |      | NGVCREG |
| *s,d*     | Regions in GVC module     |      | GVCREG  |

*Table: Modified existing GTAP coefficients and newly added GVC module
coefficients*

| Coefficient     | Description                                             | GAMS | GEMPACK            |
|------------------|--------------------|------------------|------------------|
| VMAC(c,aa,s,d)  | import flows by source and agent, at cif prices         |      | VMAC(c,aa,s,d)     |
| VMAB(c,aa,s,d)  | import flows by source and agent, at basic prices       |      | VMAB(c,aa,s,d)     |
| MATAX(c,aa,s,d) | agent-spec. import tariff revevenue on c from s to d    |      | MATAX(c,aa,s,d)    |
| ESUBM2(c,aa,r)  | region-specific elast. of sub. among imports c by agent |      | GVC_ESUBM2(c,aa,r) |

*Table: Modified GTAP variables*

| Variable        | Description                                                                   | GAMS | GEMPACK                |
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
