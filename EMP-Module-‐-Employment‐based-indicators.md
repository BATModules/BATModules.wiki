# Employment indicators

*Modular enhancement of trade analysis with simulation models in GAMS or GEMPACK developed by:*

### Marijke Kuiper (Wageningen Economic Research)

 

## Objective

This modules provides an extension for global CGE models to provide additional detail on employment and labour income distribution indicators (real wgaes perr worker, poverty headcount measures, poverty gap indices and Palma ratio).

## Applicability & incompatibilities

The code requires data on the number of people employed by sector. The extension is developed using proprietary data from [IMPACTECON](https://impactecon.com/store/). Data on the number of people employed by gender and skill are available free of charge from the [World Bank gendered disaggregate labour database](https://datatopics.worldbank.org/gdld/). These were not used in the development of the module as a quick assessment of these data raised some serious concerns. The code will work with any model containing variables linked to employment quantities and labour payments by type of worker and sector.

The code uses standard GTAP v7 naming conventions for data and variables from the target model. There are very limited additions to the target model that will only affect results if a closure swap is implemented whereby the new *labforce* variable is set exogenous and the standard GTAP labour endowment variable *qe* is made endogenous.

## Link to target model

The table below lists how the new variables and indicators are linked to standard GTAP v7 variables and coefficients in the target model. The figure summarizing the interactions between the target model and the module shows that the module extends the model database by adding the number of workers. The number of workers by type, sector and region are updated in the simulation. If the labour force in number of workers (*labforce(l,r)*) is set exogenous the model results will be influenced by this module. None of the other additions from this module affect model results.

#### *Table: Link between the new module variables and standard GTAP v7 variables*

| Module variables | GTAP variable | GTAP variable description                             |
|----------------|----------------|-----------------------------------------|
| labforce(l,r)    | qfe(l,a,r)    | demand for endowment e by activity a in region r      |
| QLAB(l,a,r)      | qfe(l,a,r)    | idem                                                  |
| labgap(l,r)      | qe(l,r)       | supply of mobile and sluggish endowment e in region r |

#### *Table: Link between the new module post-simulation indicators and standard GTAP v7 variables or coefficients*

| Module indicators | GTAP variable/coefficient | GTAP Variable/coefficient description                         |
|-----------------|-----------------|---------------------------------------|
| WAGE_R(l,a,r)     | ppriv(r)                  | price index for priv. household cons. expenditure in region r |
| WAGE_R(l,a,r)     | EVOS(l,a,r)               | value of e for use by a in r at supplier (after tax) prices   |

All other module indicators are based on WAGE_R(l,a,r) and thus indirectly connected to ppriv(r) and EVOS(l,a,r).

``` mermaid
classDiagram

  TargetModel <|--  ExtendedDatabase
  UpdatedDatabase <|-- TargetModel
  PostSimModule <|-- UpdatedDatabase

  ExtendedDatabase: Add QLAB coefficient detailing number of workers by sector and region

  UpdatedDatabase: Update number of workers by sector using target model variables

  TargetModel: Models using GTAP data and providing changes in number of workers by sector

  PostSimModule: Post-simulation wage-based indicators (real (PPP) wages, poverty lines, poverty gap, Palma ratio)
```

## Module description

This section describes (1) motivation and context of the module; (2) tracing labour in number of workers; (3) post-simulation indicators on employment, wages and wage distribution; (4) data considerations.

### Motivation and context

Employment and wages are a core concern of governments as they have a direct bearing on the income distribution and thus poverty and other key policy outcomes. CGE models are in theory well-placed to address both employment and wage impacts of (trade) policies as both are endogenous and thus responsive to policy changes. Most global CGE models, however, base their employment data on the GTAP database which only provides dollar values of payments to labour but lacks data on the number of people employed or the hours worked. Combined with the assumption of a single regional household in the GTAP database these data do not allow an analysis of changes in income distribution, number of jobs nor in the distribution of income across workers in different sectors.

This employment module provides additional detail on employment and labour income distribution which can be derived if data on the number of workers are added to the analysis. These measures only provide a partial assessment of changes in income by not capturing capital income nor government transfers. The definition of employment on the basis of number of workers used in the currently available databases furthermore lacks the number of hours worked which can greatly affect the imputed wages. For example in some high income regions wages in food service sectors are implausibly low which is likely due to high rates of part-time employment. Results thus need to be interpreted with caution and an option to filter outliers from the wage data is included in the code. Despite these limitations these indicators provide insight in changes a key source of income for many households. Quantifying changes in employment and wages provides important first clues on the distributional impacts of (trade) policies. This may affect the general public acceptance as well as help identify vulnerable groups of workers that may need income support.

### Tracing labour in number of workers

In the absence of data, the standard GTAP database and model define labour use and labour force in terms of effective economic units derived from the dollar values of labour payments. To introduce new data on labour in terms of workers we do not replace the initialization of the existing GTAP definition of labour use (*qfe(e,a,r)*) but introduce a new variable capturing changes in the labour force (*labforce(l,r)*) measured in million workers. This new definition allows us to impose a constraint on the use of labour that respects material balance requirements without having to adjust the main model. The substitution possibilities in nested-CES production functions can introduce imbalances in the physical quantities. Alternative functional forms have been developed to avoid imbalances, see for example Horridge (2021) on a consistent aggregation using the CRETH function. A less intrusive approach in terms of data requirements and model adjustments is to distinguish labour in physical quantities from labour in effective economic units based on dollar values. This also introduces the option to revert to the original model set-up through a closure swap, i.e. by changing the definition of exogenous and endogenous variables. To this end we define the following equation linking the percentage change in labour force (initialized at the number of workers in millions) to the percentage change in demand for labour by activities in effective economic units:

*labforce(l,r)* \* ∑a *QLAB9l,r)* = ∑a *QLAB(l,r)* \*qfe(l,a,r)*.

where *l* is the set of labour types, *a* is the set activities (sectors) and *r* is the set of regions. This equation computes the percentage change in labour force as the quantity weighted sum of labour demanded by sectors: *QLAB*­(*l,a,r*) is the number of workers by type, activity and region measured in millions of workers, which is updated with the percentage change in labour demand *qfe(l,a,r)*. a standrad GTAP variable. The demand for workers (*qfe(l,a,r)*) is determined in the model using the nested-CES production functions and total availability of labour measured in effective economic units (*qe(l,r)*). Percentage changes in effective economic units (*qe(l,r)*). are driven by a market equilibrium defined in effective economic units for mobile endowments:

*qe(l,r)* \* ∑a *EVFB(l,r)* = ∑a *EVFB(l,r)* \* *qfe(l,a,r)*.

where *EVFB(l,a,r)*is the expenditure on labour in million dollars. Comparing the two equationsit is obvious that *labforce(l,r)* and *qe(l,r)* are both driven by sector demand for labour (*qfe(­l,a,r)*) but use different weights: number of workers versus value of payments to workers. Their developments will thus diverge over time. We define this divergence as *labgap(l,r)*:

*labforce(l,r)* = *qe(l,r)*+ *labgap(l,r)*

Under the standard GTAP closure *qe(l,r)* is set exogenous to follow the projections of the labour force. If we maintain this closure the developments in *labforce(l,r)* may diverge from a projected in terms of number of workers. To avoid such a divergence we can apply a closure swap making the *labforce(l,r)* variable exogeneous and controlled via projections in development of the labour force while *qe(l,r)* becomes endogenous to assure that the standard market equilibrium for labour in effective economic units is still satisfied. In both closures the *labgap(l,r)* slack variable provides an endogenous measure of the extent to which the two labour force variables diverge. Note that implementing the closure swap affects the model solution through the quanity weighed constraint now imposed on the total change in labour demand (first equation above).

### Post-simulation indicators on employment, wages and wage distribution

Post-simulation indicators can in part be directly computed from the model variables. The poverty and inequality measures, however, require additional data and more complex calculations. The post-simulation indicators are therefore computed through an R script which also pulls additional data from the [World Development Indicators](https://databank.worldbank.org/source/world-development-indicators).

With the number of workers by type and sector (*QLAB*­(*l,a,r*)) added by the module employment can be analyzed in detail or aggregated to any grouping of sectors and/or types of labourto provide a more concise presentation of results, for example shifts between agricultural and non-agricultural employment. It should be noted that this employment measure rough in the sense that it does not capture the number of hours worked. To be specific the number of workers according to the [ILO definition](https://ilostat.ilo.org/resources/concepts-and-definitions/description-labour-force-statistics/): “Employment comprises all persons of working age who during a specified brief period, such as one week or one day, were in the following categories: a) paid employment (whether at work or with a job but not at work); or b) self-employment (whether at work or with an enterprise but not at work).” There may thus be (large) differences with employment measured in terms of full-time equivalents (FTE). The detailed data on employment can be aggregated to any grouping of sectors and/or

Combining the employment with standard GTAP coefficients wages easily derived are:

-   Wage costs to producers after labour taxes paid by producers EVFP9l,a,r)/QLAB(l,a,r)

-   Wages at market prices: EVFB(l,a,r)/QLAB(l,a,r)

-   Wages received by workers after direct income taxes:  EVOS(l,a,r)/QLAB(l,a,r)

We focus our wage indicators on the last one, wages received by workers, providing a measure of disposable wage income. We express all wages per worker and per day as this eases the comparison to poverty lines. The wage-based poverty measures will differ from household-based measures normally used for poverty assessments as we exclude other sources of income (from capital including land), government transfers, other government taxes levied at household income sources and remittances. We also express all wages on the basis of the number of workers not accounting for the number of hours worked, which may bias our wages downwards in case of part-time contracts. On the other hand we do not account for dependents for which the workers need to provide, which is included in household-based poverty assessments. This will bias our wages upwards compared to poverty measures computed from household income. Given these restrictions wage-based poverty indicators need to be interpreted with care. Expressing them in terms of percentage changes will provide a more robust indication of how (trade) policies affect labour income by changing wages and allocation of workers over sectors.

#### *Table: Employment, wage and wage income distribution indicators*

| Indicator                                        | Description                                                                                                                                                                                                                                                                                                                | Calculation                                                                                                                                                                                                                                                                                                                  |
|--------------|-----------------------------|-----------------------------|
| *Employment*                                     | Number of workers by occupation, sector and region (number of workers)                                                                                                                                                                                                                                                     | *QLAB*­(*l,a,r*)                                                                                                                                                                                                                                                                                                              |
| *Real disposable wage by sector (\$/worker/day)* | Real wage computed from after income tax payments to labour (EVOS), deflated by the standard GTAP v7 price index variable (ppriv) and computed per day to ease comparison with poverty lines                                                                                                                               | *WAGE_R(l,a,r) = ((1-ppriv(r)/100)∙(EVOS(l,a,r) / QLAB(l,a,r)))/365.25*                                                                                                                                                                                                                                                      |
| *Wage in purchasing power parities (PPP)*        | Disposable wage converted to purchasing power parity values. Requires additional data converting current dollars to purchasing parity values which can be obtained from the [WDI](https://databank.worldbank.org/source/world-development-indicators).                                                                     | *WAGE_PPP(l,a,r) = PPP(r) ∙WAGE_R(l,a,a)*                                                                                                                                                                                                                                                                                    |
| *Wage in 2017 PPP*                               | Defining wages in constant year Y PPP \$ to allow direct comparison to international poverty lines. Currently SGDs use 2017 PPP dollars. Depending on database reference year may require deflaors that can be obfained from [WDI](https://databank.worldbank.org/source/world-development-indicators).                    | *WAGE_Y(l,a,r) = DEFL_Y ∙ WAGE_PPP(l,a,r)*                                                                                                                                                                                                                                                                                   |
| *Headcount of working poor*                      | Comparison of the wages in constant PPP \$ to international poverty line Z provides a measure of the number of workers below the poverty line (headcount index P0 or poverty rate). Can for each region r be computed by occupation type l or in over all occupations to get a regional poverty rate for the working poor. | *L_P0(l,r) = 1/ N ∙ ∑a I(WAGE_Y(l,a,r) \< Z) ∙ QLAB(l,a,r)* where *N* is the total number of workers (*∑a QLABl,a,r*) and *I()* is an indicator function becoming 1 in case a worker of occupation l in sector a and region r earns less than the international poverty line *Z* (thus counting the number of working poor). |
| *Working poverty gap index (“depth of poverty”)* | Measurement of the extent to which poor workers fall below poverty line Z, summarized as the average extent to which poor workers are below the poverty line. Expressed as a percentage of the poverty line which can be interpreted as the amount needed to eliminate working poverty.                                    | *L_P1(l,r) = 1/N ∙∑a G(l,a,r)/Z* with *G(l,a,r) = (Z - WAGE_Y(l,a,r)) ∙ I(WAGE_Y(l,a,r) \< Z)* where *I()* is an indicator function becoming 1 in case a worker of type *l* in sector *a* and region *r* earns less than the international poverty line *Z*.                                                                 |
| *Wage-based Palma ratio*                         | Palma ratio computed on wage incomes only (excludes capital income, transfers and other income sources)                                                                                                                                                                                                                    | *Share in labour income top 10% / Share in labour income bottom 40%*                                                                                                                                                                                                                                                         |

International poverty lines are currently expressed in 2017 purchasing power parity (PPP) dollars which account for the different price levels in countries. Using data from the World Bank we can convert the indicators from the MAGNET reference year to PPP values and express them in constant 2017 PPP dollars. For the poverty indicators there are four commonly used poverty lines (Jolliffe et al., 2022, all expressed in 2017 PPP \$):

-   Extreme poverty: 2.15 \$/day

-   Poverty in lower-middle income regions: 3.65 \$/day

-   Poverty in upper-middle income regions: 6.85 \$/day

-   Region-specific societal poverty line: max{2.15\$/day, 50% of median consumption}

The extreme poverty line is most relevant in low income regions while the other poverty lines are used to monitor poverty in regions with a lower incidence of poverty. The last poverty line is region-specific. We compute a version based on median wages as all our measures are wage based.

For each of the poverty lines we can compare wages per type of worker and sector to assess the number of working poor. This can then be expressed as a headcount rate expressing the working poor as a percentage of total number of workers. Aggregations can be made over the workers and/or sectors to get a regional assessments or use the detail to analyse poverty hot-spots. The poverty lines can also be used to compute the poverty gap index providing a measure of what is often called the “depth of poverty”, i.e. measuring the extent to which the poor are below the poverty line. The index can be interpreted as providing the share of the poverty line used in the calculation needed to lift all poor out of poverty through perfectly efficient income transfers. While more transfers will be needed in less than perfect reality, this number provides more context to the poverty rates by providing a sense of whether income of the poor is close to the poverty line or if there are a substantial number of workers earning much less than the poverty line. The headcount and depth of poverty are wage-income variations of the Foster-Greer-Thorbecke (FGT) family of poverty measures first described in Foster at el. (1984). Calculations are adapted from descriptions provided by training materials of the [ILO](https://www.ilo.org/wcmsp5/groups/public/---americas/---ro-lima/---sro-port_of_spain/documents/presentation/wcms_304851.pdf).

The Palma ratio does not rely on poverty measures but provides insight in the distribution of labour income. It is computed as the share of the labour income of the richest 10 percent divided by the income of the poorest 40 percent. An increase in the Palma ratio thus signals an increase in inequality of labour income. The Palma ratio is preferred over the GINI indicator traditionally used, as empirical data indicate that changes in income occur mostly at the tails of the distribution. The GINI coefficient tends to be insensitive to these shifts between the richest and the poorest, falsely suggesting a stable income distribution. The Palma ratio in contrast focuses on the tails where empirically changes in income distribution have occurred (Cobham et al., 2016).

### Data considerations

In contrast to the concern of policymakers with employment and wages comparable data with detailed global coverage required for modelling employment and wages in a global CGE are not available. ILOSTAT, the main source of consistent data with global coverage, has data on wages but not with respect to wages by occupation and sector needed to match the details in the GTAP database. [ILO wage data](https://ilostat.ilo.org/topics/wages/) are only provided by sex and occupation, or by sex and economic activity. The World Bank has released a [gendered database](https://datatopics.worldbank.org/gdld/) derived from household survey and national level data detailing the employment by sex, skill (skilled and unskilled) and sector matching the GTAP V10 database. A first check on the data for the Netherlands in this database unfortunately reveals serious concerns. First of all the total number of workers matches the labour force in the Netherlands from the national statistics bureau, which implies that unemployed workers are allocated to sectors which appears incorrect. Second, the female share in workers in the GDLD is 26% while being 46% according to national statistics. This may be due to an incorrect combination of worked hours and number of works as women tend to hold more part-time contracts. But in that case the database should be expressed in some measure of hours worked (like full-time equivalents, or FTE) and not in number of people.

The scarcity of data on wages by occupation and sector is due to inconsistent and incomplete reporting of wage data by countries, as described in detail in Freeman & Oostendorp (2001). They have used the October Inquiry of the ILO to construct a database of wages by occupation and industrial sectors for 1953 to 2008, the Occupational Wages around the World ([OWW](https://www.nber.org/research/data/occupational-wages-around-world-oww-database)) Database. The challenges they faced in constructing a consistent global dataset are illustrated by only 5.7% of the reported wages using the same definition (Freeman & Oostendorp, 2001, p. 380). Their database has not been updated since and the ILOSTAT database also does not appear to include the October Inquiry data any more. One relevant finding from their analysis is that there was no significant change in occupational wage structures in the 1980s and 1990s. This supports the use of their wage distribution data to update the wage and employment data for more recent GTAP database versions.

Being the only database on wages by occupation and sector the OWW database is also underpinning the labour payments by occupation in the GTAP v10 database used by MAGNET (Walmsley & Carrico, 2016). The implied number of workers by sector is not made available by GTAP, but can be purchased from Walmsley from [IMPACTECON](https://impactecon.com/downloads/labor-data/). Combining the number of workers with the labour payments from the GTAP database provides a detailed insight in wage differences. For example, in case of the data compatible with the most recent version of the GTAP database (v11) data are provided for 5 occupations by , 65 sectors and 160 country/regions.

## GEMPACK implementation

The implementation of the module in GEMPACK follows the BATModel coding guidelines, including a short code (EMP_ for employment) added to module-specific elements to minimize the risk of duplicating names in target models. The code consists of a few lines introducing a new coefficient with the number of workers by sector (*QLAB*­(*l,a,r*), which needs to be added to the basedata from which the model starts, updated with the standard GTAP variable qfe(*l,a,r*). The new variables (*labforce(l,r)* and *labgap(l,r)*) are introduced as endogenous with the equations defined above. To switch the model to targeting the new worker-based labour force instead of the standard GTAP closure where the labour force in economic units (*qe(l,r)*) is exogenous *labforce(l,r)* can be swapped with *qe(l,r)* for the labour endowments (in the command file).

To ease the connection to a target model the code has been structured in the following sections:

-   *GTAP input files*: files from which data are read, using standard GTAP v7 naming

-   *GTAP sets definitions*: standard GTAP v7 sets used in the module

-   *GTAP variables*: standard GTAP v7 variables used in the module

-   *New sets*: sets specific to this module

-   *Employment coefficients & variables*: defining coefficients and variables with the accompanying equations

## R implementation

The R code is based on reading data files from a model coded in GEMPACK. The code is structured as follows:

-   *Defining input data files*: here paths to the model solution files need to be defined (INPUT FILES)

-   *Mapping model regions to GTAP v10 or v11 regions*: provide a a csv file which maps the model regions (column called REG) to GTAP regions (column called DREG) and run code to rename the v10 or v11 headers to DREG so a proper mapping to tehe model aggregation can be made.

-   to GTAP v10 (denoted by gtap141) or v11 (denoted by gtap160) regions. See also the accompanying file mapping GTAP v10 and v11 regions to iso country codes used in various databases.

-   *Reading data from model (solution) files*: employment, labour payments, GDP, household income, population

-   *Get country level data from WDI*: GDP data to convert to 2017 PPP dollars is collected using the model region to GTAP region mapping to aggregate the country level WDI data.

-   *Compute the employment and income indicators* on the full database

-   *Compute the employment and income indicators on a database where implausible wages are filtered*: using the interquartile range to set plausible bounds, where needed with manual (hardcoded) adjustments for a specific database

-   *Write the results to csv* files for further analysis

## References

Cobham, A., Schlögl, L., & Sumner, A. (2016). Inequality and the Tails: The Palma Proposition and Ratio. Global Policy, 7(1), 25–36. <https://doi.org/10.1111/1758-5899.12320>

Foster, J., Greer, J., & Thorbecke, E. (1984). A Class of Decomposable Poverty Measures. Econometrica, 52(3), 761–766. <https://doi.org/10.2307/1913475>

Freeman, R. B., & Oostendorp, R. H. (2001). The Occupational Wages around the World data file. International Labour Review, 140(4), 379–401. <https://doi.org/10.1111/j.1564-913X.2001.tb00223.x>

Horridge, M. (2021). *Using CRETH to make quantities add up without efficiency bias* (CoPS/IMPACT Working Paper G-325). Centre of Policy Studies, Victoria University. <https://www.copsmodels.com/ftp/workpapr/g-325.pdf>

Jolliffe, D., Mahler, D. G., Lakner, C., Atamanov, A., & Tetteh-Baah, S. K. (2022). Assessing the Impact of the 2017 PPPs on the International Poverty Line and Global Poverty (Policy Research Working Paper 9941). World Bank.

Walmsley, T., & Carrico, C. (2016). Chapter 12.B Disaggregating Labor Payments. 17
