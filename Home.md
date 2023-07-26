![BATModel_logowide](https://github.com/BATModules/BATModules/blob/main/images/BATModel_logo_wide.png)


Welcome to the BATModules Wiki! Here you can find documentation of the modules developed in the [BATModel project](https://www.batmodel.eu/) to enhance the modelling of agri-food trade policies. If you know what you are looking for you can directly access the documentation through the links in the sidebar. Else you can browse through the table below which provides a short description of the objective of each module, with links to the associated documentation and code.

| Module | Objective |Doc. |Code |Code |
| ---- | ---- | ---- | ---- | ---- |
| **Regional environmental impact** | A top-down link from a GTAP-based CGE model to CAPRI. The CGE model provides price changes and CAPRI computes environmental regional environmental impacts. | [Wiki](https://github.com/BATModules/BATModules/wiki/Module-1.2-Regional-Environmental-Impacts) | [GAMS](https://github.com/BATModules/BATModules/tree/main/1.2-env-impacts/code)|
|**Remove self-trade from a GTAP database**| The standard GTAP data aggregation procedure joins regional endowments while keeping within-region trade separate. This is conceptually inconsistent and complicates analysis of trade impacts as well as tracing direct and indirect impacts through global value chains. The self-trade removal module can be included in the data preparation process, moving self-trade that appears when aggregating countries or regions to domestic supply. The resulting database will have zero trade within model regions, simplifying international trade analysis to trade between model regions.| [Wiki](https://github.com/BATModules/BATModules/wiki/RST-Module-%E2%80%90-Remove-self%E2%80%90trade-from-aggregated-GTAP-regions) | | [GEMPACK](https://github.com/BATModules/BATModules/tree/main/RemoveSelfTrade/GEMPACK)

[![CC BY 4.0][cc-by-shield]][cc-by] 
The documentation in this Wiki is licensed under a
[Creative Commons Attribution 4.0 International License][cc-by]. [![CC BY 4.0][cc-by-image]][cc-by]

[cc-by]: http://creativecommons.org/licenses/by/4.0/
[cc-by-image]: https://i.creativecommons.org/l/by/4.0/88x31.png
[cc-by-shield]: https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg



![BATModel_EUacknowledgement](https://github.com/BATModules/BATModules/blob/main/images/BATModel_EUAcknowledgement_bottom.png)
