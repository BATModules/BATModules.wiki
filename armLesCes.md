![BATModel_logo_round](https://github.com/BATModules/BATModules/assets/172267747/0466acb9-bcdd-46bf-be93-2c74a7b0652b)

# Armington with Commitment terms (ARM-LES)

*By Wolfgang Britz (University of Bonn)*

### **Introduction**

This module allows introducing constant terms similar to a LES function in the bi-lateral import demand equations driven otherwise by a CES function. This allows dampening or increases the price responsivness of selected bi-lateral trade flows, for instance, to counteract the “small shares stay small” problem of the standard CES approach.

### **Objectives**

This module allows introducing constant terms similar to a LES function in the bi-lateral import demand equations driven otherwise by a CES function. This allows dampening or increases the price responsivness of selected bi-lateral trade flows, for instance, to counteract the “small shares stay small” problem of the standard CES approach.

As seen from the following graphic with equations in mathematical notation, main differences to the usual CES aggregate are that (1) the Marshallians comprise constant terms c, (2) the exhaustion price is different from dual price CES index, (3) non-committed expenditure need to be calculated, which defines utility via exhaustion, and (4) the average import price used in the remainder of the model needs to be defined from expenditure exhaustion:
![grafik](https://github.com/BATModules/BATModules/assets/172267747/a40da818-9076-4c3a-8b49-1c885a01006f)

In the standard Armington formulation, the total import demand xmt is usually set to utility u at the benchmark. This equality no longer holds if constant terms are present. Moreover, the average prices of imports 𝑝̂ used in the remainder of the model now differs from the CES price index 𝑝̃. It is implicitly defined via three equations. The first one defines the non-committed expenditures 𝑛𝑐𝑒 by subtracting the cost of the commitments at given product prices 𝑝 from the total expenditure 𝑒 which is defined in the remainder of the model. This allows to define utility u from the CES price index and in turn the exhaustion price.

![grafik](https://github.com/BATModules/BATModules/assets/172267747/2e869097-cac8-42b2-9359-7208f5021927)

The implementation in CGEBox adds the extension as an additional module which can be activated on the GUI as shown below. If this is the case, the user can select both the products (left panel) and importers and exporters (right panels) for which the Armington with commitment terms shall be activated. The second observations are defined based on two inputs: (1) the desired change at a 10% price drop relative to the standard Armington case, defined as a multiplier (“boost factor”), and (2) the maximal bilateral trade flow share for which a higher price responsiveness is desired.
![grafik](https://github.com/BATModules/BATModules/assets/172267747/57643e49-1fad-4380-9e7f-f22a85d161b3)

### **Benchmarking**
In opposite to the standard CES case, the LES-CES solution has an additional vector of product specific parameters. One set of import demand observations at a given substitution elasticity does hence not allow to identify both the share parameters and these additional constant terms. In order to proceed, a second set of “artificial” observations is introduced which described the desired changes in import shares relative to the standard model at a 10% price drop on the bi-lateral trade link.

The benchmarking process uses a separate NLP model, defined solely for one nation, product combination, which comprises the variables and equations from the LES-CES system, namely, for two set of observations of import prices and quantities called calPoints. This small model can also be used as a didactic one to experiment with expanded CES Armington model outside of the CGE model itself.
During calibration the share parameter v_s and the commitment terms v_c are to be defined such that the differences between the given second Marshallians observations p_x and the endogenous one v_x become minimal.

The benchmarking model comprises the following equations:
(1) Definition of the CES price index v_pindCes based on the usual dual CES price aggregator, at given prices p_p:
![grafik](https://github.com/BATModules/BATModules/assets/172267747/b3cfe97b-9a1d-4bcf-b673-c942357eaa4e)

(2) Definition of non-commited expenditure v_nonComE. Note that the given budget for imports v_bud is fixed during benachmarking.
![grafik](https://github.com/BATModules/BATModules/assets/172267747/b319b105-4ebe-4e0f-ba4e-ca1ed6d58882)

(3) Indirect definition of utility v_u (which differs from total import quantity by the commitment terms) from non-commited expenditure and CES price index based on expenditure exhaustion:
![grafik](https://github.com/BATModules/BATModules/assets/172267747/bcd7b289-527a-4760-b4a7-ac5516e9e809)

(4) Marshallian demands v_x, the difference to the standard CES being the constant terms v_c:
![grafik](https://github.com/BATModules/BATModules/assets/172267747/c27b52b8-333f-496f-a4c7-e09c4778b7f3)

(5) Exhaustion price index v_impp
![grafik](https://github.com/BATModules/BATModules/assets/172267747/e2562721-36a6-4cbe-b5b1-5907f921712e)

(6) Adding up of endogenous share parameters v_s:
![grafik](https://github.com/BATModules/BATModules/assets/172267747/9d02e2a6-c054-4d43-8ed3-478ed133768f)

(7) Inequality to make sure that Marshallian demand exceed commitment terms (to avoid that v_x is driven into the negative domain during simulation):
![grafik](https://github.com/BATModules/BATModules/assets/172267747/e663d500-dcf2-4587-acc5-b7be51fa800e)

(8) The objection function is defined as follows:
![grafik](https://github.com/BATModules/BATModules/assets/172267747/233e4b25-8e0c-45d9-959e-8ed8b3fe3ef9)
This equation minimizes squared relative difference between “artificial” observation and calibrated one (artificial observation are likely not be consistent to functional form, while the benchmark observations need to be recovered to let themodel calibrate, i.e. the x at benchmark are fixed)

An additional equation is needed if the MRIO extension is switched on, where tariffs and import shares are given for each MRIO agent:
![grafik](https://github.com/BATModules/BATModules/assets/172267747/109bb288-de29-4700-9986-cb41c449a312)

For the benchmarking, the user can (1) define a multiplicative factor which defines the change in import demand relative to the standard Armington when the c.i.f. price drops by 10% (which can be also understood as a drop in the tariff), (2) define a thresholds for the flows to boost.
Accordingly, the benchmarking code first calculates the Marshallians under the standard reponse:
![grafik](https://github.com/BATModules/BATModules/assets/172267747/498d6a74-a1e6-4921-8734-e1349483766a)

and defines from there “expert” points for the two cases, i.e. expected unchanged response and boosted
![grafik](https://github.com/BATModules/BATModules/assets/172267747/ab0a3675-db4a-4f7f-8120-8e670c0f331f)

The remainder code can be found in “armLesCes\armLesCES_cal.gms”.

### **Module description**

The e_xw equation for bi-lateral import demand in the GTAP Standard model is replaced by the following one called e_xwArmLesCes which considers simultaneously the standard case without and case with commitment terms. The cases where the commitment terms are considered as defined by a cross of importing countries and products arm_LES_CES(rnat,i):
![grafik](https://github.com/BATModules/BATModules/assets/172267747/94c2d8a1-f3e9-4e28-8534-9538ee9fa040)

The sole difference in here is that the utility aggregate from the import flows, aka total import demand by the agent, is captured by the variable xmt for the standard case and xmtU for the case with commitments. A problem might provide negative commitment terms which can provoke a situation where the adding the commitments to the usual share driven demands from a CES function implies a negative demand quantity. Therefore, the user can switch on a “fugding” mechanism which adds the following code to the equation:

![grafik](https://github.com/BATModules/BATModules/assets/172267747/fd8220c3-96fa-4880-86ef-c0736e5a4856)

It applies a Veelken-Ulbrich smoothing function which replaces a min() operator to ensure that xw is strictly positive. The average price of imports differs between the case with and without commitments:

![grafik](https://github.com/BATModules/BATModules/assets/172267747/a3895525-1255-455e-8ca6-45fc0a87a8ae)
![grafik](https://github.com/BATModules/BATModules/assets/172267747/b89308fb-dc32-4de1-813a-686289d9cf1e)

as also seen from the mathematical notation above. The usual case without commitments defined the average import prices (= exhaustion) price from the CES dual price index aggregator directly. If commitments are present, the price index pmtU is different from this exhaustion price.
The exhaustion price pmt is instead calculated from the non-committed expenditures, by subtracting from the total import expenditure (xmt times pmt) the value of the commit terms, at c.i.f. plus tariffs):

![grafik](https://github.com/BATModules/BATModules/assets/172267747/4699e01b-41a2-4df8-b350-501872811ab5)

Dividing the value of the non-committed expenditures by the price index gives the utility aggregate to distribute:
![grafik](https://github.com/BATModules/BATModules/assets/172267747/ed734a84-7069-4dfa-8bc9-8ba07372bc32)

The exhaustion price can be calculated from the expenditure differences:
![grafik](https://github.com/BATModules/BATModules/assets/172267747/48c3c13b-a007-48fc-8e9b-62673f94c1be)

### **Technical documentation**
For full documentation, consult the [CGEBox Documentation](https://www.ilr1.uni-bonn.de/en/research/research-groups/economic-modeling-of-agricultural-systems/media/cgebox_gui.pdf/@@download/file/cgebox_GUI.pdf).  

### **Appendix**

![BATModel_EUAcknowledgement_bottom](https://github.com/BATModules/BATModules/assets/172267747/eee72207-7bf4-4b0a-b44f-f0f2f6e45e1b)
