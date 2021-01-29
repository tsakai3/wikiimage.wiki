## Overview
Please read 
[TRE paper](https://doi.org/10.1016/j.tre.2020.102017)
or
[Preprint](https://www.researchgate.net/profile/Takanori_Sakai2/publication/342716925_SimMobility_Freight_An_Agent-Based_Urban_Freight_Simulator_for_Evaluating_Logistics_Solutions/links/5f034937a6fdcc4ca44eb7d6/SimMobility-Freight-An-Agent-Based-Urban-Freight-Simulator-for-Evaluating-Logistics-Solutions.pdf)
for the model flow and specification.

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
> * `models <-          c( "SELECT * from freight.m1_shipper_identification",`
> *                       `"SELECT * from freight.m2_production_commodity_type_fgv4_ai",`
> *                       `"SELECT * from freight.m3_production_fgv4_ai",`
> *                       `"SELECT * from freight.m5_consumption_commodity_type_fgv4_ai",`
> *                       `"SELECT * from freight.m6_consumption_fgv4_ai",`
> *                       `"SELECT * from freight.m7a_one_contract_fgv3_taka",`
> *                       `"SELECT * from freight.m7b_first_contract_size_fgv3_taka",`
> *                       `"SELECT * from freight.m7c_parameter_relation_fgv3_taka",`
> *                       `"SELECT * from freight.m7d_number_of_suppliers_fgv3_taka",`
> *                       `"SELECT * from freight.m8_supplier_selection_fgv3_taka",`
> *                       `"SELECT * from freight.m9_shipment_size_fgv3_taka"  `
> * `)`
> * `#################################`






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

### 2 Model
synpop.establishment
synpop.building_match              #ONLY FOR SINGAPORE
synpop_boston_12.sla_building"     #ONLY FOR SINGAPORE
synpop_boston_12.sla_addresses"    #ONLY FOR SINGAPORE
demand.postcode_node_map"
freight.import_export_address"     #ONLY FOR SINGAPORE
freight.estb_wt_zoning_mtz1169"
freight.industry_conversion"       #ONLY FOR SINGAPORE
freight.zone_zone_distance_lt"
freight.commodity_conversion
freight.external_trip_point 
freight.external_generation 
freight.commodityattributes
freight.nodes_within_chinatown  # ONLY FOR SINGAPORE
freight.nodes_within_orchard"   # ONLY FOR SINGAPORE
freight.estb_density2012


