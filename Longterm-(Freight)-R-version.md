## Overview
Please read 
[TRE paper](https://doi.org/10.1016/j.tre.2020.102017)
or
[Preprint](https://www.researchgate.net/profile/Takanori_Sakai2/publication/342716925_SimMobility_Freight_An_Agent-Based_Urban_Freight_Simulator_for_Evaluating_Logistics_Solutions/links/5f034937a6fdcc4ca44eb7d6/SimMobility-Freight-An-Agent-Based-Urban-Freight-Simulator-for-Evaluating-Logistics-Solutions.pdf)
for the model flow and specification.

[Code list for commodity and establishment type](https://github.com/smart-fm/simmobility/wiki/Code-List-for-Freight-Models)

[SimMobilityFreight Base Model Parameters (PDF)](https://github.com/tsakai3/wikiimage/blob/main/200123_SM_Freight_base_model_estimations.pdf)

## Update from C++ version

* Shipment size model was updated to make it sensitive to toll.
* How to process the input tables was updated for non-Singapore simulations, specifically for Auto-Innovative Prototype city.
* Maximum production / consumption per establishment was added.
* Maximum contract size was added.


## How to Run

### Default Run
Use Code180608_FreightLT_all_210104.R **(MAIN)** to run Freight Long-Term. This will call the following R codes.
* source("Code18020501_FreightLT_FGM_1_prod_201110.R")
* source("Code21010801_FeightLT_FGM_prod_maximum_adj.R")
* source("Code18020501_FreightLT_FGM_2_cons_201110.R")
(This code further calls `source("Code21010802_FeightLT_FGM_cons_maximum_adj.R"`) 
* source("Code18030701_FreightLT_SCM_210104.R")
* source("Code20071301_Freight_LT_newShipmentsize_input_210104.R")   
* source("Code18041601_Freight_LT_SHIPMENT_tollsensitive_210104.R")  

### Key settings
(For finding lines to be changed, use "search" in the text editor.)

#### Main inputs (MAIN)

> * `### Specify Working Directory ###`
> * `specify_wd         <- "XXX"`
> * `#################################`

> * `#### specify output ############`
> * `specify_output_loc <- c("freight" , "contract")  `
> * `################################`

> * `#### specify models ##############`
> * `models <-          c( XXXX )`
> * `#################################`

(Also look at input tables below.)

> * `#### specify other tables #############`
> * `ipt_est <- "SELECT * from synpop.establishment`
> * `ipt_bum <- "SELECT * from synpop.building_match`
> * `ipt_bld <- "SELECT * from synpo.sla_building`
> * `ipt_adr <- "SELECT * from synpop.sla_addresses`
> * `ipt_pnm <- "SELECT * from demand.postcode_node_map`
> * `ipt_iea <- "SELECT * from freight.import_export_address`
> * `ipt_ezm <- "SELECT * from freight.estb_wt_zoning_mtz1169`
> * `ipt_idc <- "SELECT * from freight.industry_conversion`
> * `ipt_zzd <- "SELECT * from freight.zone_zone_distance_lt`
> * `ipt_ccv <- "SELECT * from freight.commodity_conversion`
> * `ipt_etp <- "SELECT * from freight.external_trip_point`
> * `ipt_egr <- "SELECT * from freight.external_generation`
> * `ipt_coa <- "SELECT * from freight.commodityattributes`
> * `ipt_nct <- "SELECT * from freight.nodes_within_chinatown`
> * `ipt_noc <- "SELECT * from freight.nodes_within_orchard`
> * `ipt_eds <- "SELECT * from freight.estb_density`
> * `##########################################`

(Also look at input tables below.)

> * `##### other settings ###########`
> * `maximum_job_size_of_restaurant_service  <- 150     # maximum job size for restaurant/service estabishment`
> * `maximum_P_ton_annu                      <- 100000  # maximum annual production in tons  `
> * `maximum_C_ton_annu                      <- 100000  # maximum annual consumption in tons`
> * `max_contract_size                       <- 2000    # maximum contract size in annual-tons`
> * `################################`


## Input tables
### 1 Model
* freight.m1_shipper_identification
* freight.m2_production_commodity_type
* freight.m3_production
* freight.m5_consumption_commodity_type
* freight.m6_consumption
* freight.m7a_one_contract
* freight.m7b_first_contract_size
* freight.m7c_parameter_relation
* freight.m7d_number_of_suppliers
* freight.m8_supplier_selection
* freight.m9_shipment_size

### 2 Others
* synpop.establishment
* demand.postcode_node_map"
* freight.estb_wt_zoning_mtz1169"
* freight.zone_zone_distance_lt"
* freight.commodity_conversion
* freight.external_trip_point 
* freight.external_generation 
* freight.commodityattributes
* freight.estb_density2012

ONLY FOR SINGAPORE (empty table works for AI)
* synpop.building_match              #ONLY FOR SINGAPORE
* synpop_boston_12.sla_building"     #ONLY FOR SINGAPORE
* synpop_boston_12.sla_addresses"    #ONLY FOR SINGAPORE
* freight.import_export_address"     #ONLY FOR SINGAPORE
* freight.industry_conversion"       #ONLY FOR SINGAPORE
* freight.nodes_within_chinatown     #ONLY FOR SINGAPORE
* freight.nodes_within_orchard"      #ONLY FOR SINGAPORE
