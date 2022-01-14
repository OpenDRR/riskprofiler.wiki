## Layer Guide
- *Last updated January 13th, 2022*
- Page will be updated as layers/indexes/indicator are updated
- Layer/indexes based on current [riskprofiler Indexes](https://api.stage.riskprofiler.ca/_cat/indices/)
- Indicators to be displayed based on meeting notes from [Sept 22, 2021](https://github.com/OpenDRR/riskprofiler/wiki/Indicator-Meeting-NRCan-Hab7,-22-Sep-2021)


### Earthquake Scenarios (DSRA)
---
- All DSRA scenarios follow  ```opendrr_dsra_{scenario}_*``` format
- detailed attribute description can be found here (https://github.com/OpenDRR/earthquake-scenarios/blob/master/FINISHED/geopackages/dsra_attributes_en.xlsx)
- all indicators with (b0/r1) have 2 values, b0 = baseline, r1 = retrofit
- ```opendrr_dsra_{scenario}_indicators_b```
    - building level indicators, point geometry
    - sH_PGA
    - ~~sH_MMI~~, *N/A*
    - sD_None (b0/r1)
    - sDr_None (b0/r1)
    - sD_Slight (b0/r1)
    - sDr_Slight (b0/r1)
    - sD_Moderate (b0/r1)
    - sDr_Moderate (b0/r1)
    - sD_Extensive (b0/r1)
    - sDr_Extensive (b0/r1)
    - sD_Complete (b0/r1)
    - sDr_Complete (b0/r1)
    - sD_Collapse (b0/r1)
    - sDr_Collapse (b0/r1)
    - sC_DebrisTotal (b0/r1)
    - sC_CasDayL1 (b0/r1)
    - sC_CasDayL2 (b0/r1)
    - sC_CasDayL3 (b0/r1)
    - sC_CasDayL4 (b0/r1)
    - sC_Hshld (b0/r1)
    - ~~sCt_Shelter (b0,r1)~~, *N/A at building level*
    - sC_Res3 (b0/r1)
    - sC_Res90 (b0/r1)
    - sC_Res180 (b0/r1)
    - sC_Res360 (b0/r1)
    - sC_Empl90 (b0/r1)
    - sC_Empl180 (b0/r1)
    - sC_Empl360 (b0/r1)
    - sL_Asset (b0/r1)
    - ~~sLm_Asset (b0,r1)~~, *N/A at building level*
    - sL_Bldg (b0/r1)
    - sLr_Bldg (b0/r1)
- ```opendrr_dsra_{scenario}_indicators_s```
    - indicators aggregated to settled area, polygon geometry
    - sH_PGA
    - ~~sH_MMI~~, *N/A*
    - sDt_None (b0,r1)
    - sDtr_None (b0,r1)
    - sDt_Slight (b0,r1)
    - sDtr_Slight (b0,r1)
    - sDt_Moderate (b0,r1)
    - sDtr_Moderate (b0,r1)
    - sDt_Extensive (b0,r1)
    - sDtr_Extensive (b0,r1)
    - sDt_Complete (b0,r1)
    - sDtr_Complete (b0,r1)
    - sDt_Collapse (b0,r1)
    - sDtr_Collapse (b0,r1)
    - sCt_DebrisTotal (b0,r1)
    - sCt_CasDayL1 (b0,r1)
    - sCt_CasDayL2 (b0,r1)
    - sCt_CasDayL3 (b0,r1)
    - sCt_CasDayL4 (b0,r1)
    - sCt_Hshld (b0,r1)
    - sCt_Shelter (b0,r1)
    - sCt_Res3 (b0,r1)
    - sCt_Res30 (b0,r1)
    - sCt_Res90 (b0,r1)
    - sCt_Res180 (b0,r1)
    - sCt_Res360 (b0,r1)
    - sCt_Empl30 (b0,r1)
    - sCt_Empl90 (b0,r1)
    - sCt_Empl90 (b0,r1)
    - sCt_Empl180 (b0,r1)
    - sCt_Empl360 (b0,r1)
    - sLt_Asset (b0,r1)
    - sLm_Asset (b0,r1)
    - sLt_Bldg (b0,r1)
    - sLmr_Bldg (b0,r1)
- ```opendrr_dsra_{scenario}_indicators_csd```
    - indicators aggregated to census subdivision level, polygon geometry
    - same indicators as settled areas
- ```opendrr_dsra_{scenario}_shakemap```
    - shakemap, point geometry

### National Human Settlement Layers (NHSL)
___
- all ```NHSL layers follow opendrr_nhsl_*``` format

**Physical Eposure** - *check with Phil on indicators to be displayed*
- ```opendrr_nhsl_physical_exposure_indicators_b```
    - building level indicators, point geometry
- ```opendrr_nhsl_physical_exposure_indicators_s```
    - indicators aggregated to settled area, polygon geometry

**Social Fabric** - *check with Phil on indicators to be displayed*
- ```opendrr_nhsl_social_fabric_indicators_s```
 	- indicators aggregated to census subdivision level, polygon geometry
- ```opendrr_nhsl_social_fabric_indicators_hexgrid_5km, 10km, 25km, 50km, 100km```
    - indicators aggregated to hexagon grid ~grid spaces 5km, 10km, 25km, 50km, 100km


### Seismic Risk (PSRA)
---
- All PSRA layers follow ```opendrr_psra_*``` format
- all indicators with (b0/r1) have 2 values, b0 = baseline, r1 = retrofit
- ```opendrr_psra_indicators_b```
	- building level indicators, point geometry
		- ~~pH_MMI7~~, *N/A*
		- eAAL_Asset (b0,r1)
 		- eAALr_Asset (b0,r1)
 		- eC_Fatality (b0,r1)
		-  eCr_Fatality (b0,r1)
 		- eD_Complete (b0,r1)
 		- eD_Extensive (b0,r1)
 		- eD_Fail_Collapse (b0,r1)
- ```opendrr_psra_indicators_s```
	 - indicators aggregated to settled area, polygon geometry
    	- ~~pH_MMI7~~, *N/A*
    	- eAAtL_Asset (b0,r1)
    	- eAALm_Asset (b0,r1)
    	- eC_Fatality (b0,r1)
    	- eCr_Fatality (b0,r1)
    	- eDt_Complete (b0,r1)
    	- eDt_Extensive (b0,r1)
 		- eD_Fail_Collapse (b0,r1)
 		- eqri_abs_score (b0,r1)
 		- eqri_abs_rank (b0,r1)
 - ```opendrr_psra_indicators_csd```
    - indicators aggregated to census subdivision level, polygon geometry
    - same indicators as settled areas
 - ```opendrr_psra_src_loss``` - *check with Tiegan if any indicators to be displayed from this layer*
 - ```opendrr_psra_agg_loss_fsa```- *check with Tiegan if any indicators to be displayed from this layer*
 - ```opendrr_psra_expected_loss_fsa```- *check with Tiegan if any indicators to be displayed from this layer*
  - ~~opendrr_psra_uhs~~ *N/A*
- ~~opendrr_psra_uhs~~ *N/A*
- ~~opendrr_psra_hmaps~~ *N/A*

### Hexgrid
---
- ```opendrr_hexgrid_5km, 10km, 25km, 50km, 100km```
    - hexagon grid ~grid spaces 5im, 10km, 25km, 50km, 100km for all of Canada, polygon geometry
 - ```opendrr_sauid_hexgrid```
     - table referencing settled area to various hexgrid space geometries.