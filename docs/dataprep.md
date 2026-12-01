# Getting Started: Data Preparation for GRAT

To run GRAT, a sites layer and CSV files are required (see [Oak Valley sample dataset](https://github.com/blueraster/earth-genome-grat/tree/main/src/grat/datasets/OakValley)).
The Sites Layer table includes information on each of the recommended attributes 
that get assigned to each field in the sites layer input to GRAT. The CSV files section 
has descriptions for each of the CSV files and its associated data.

### Sites Layer
The Oak Valley sites layer was created from the [Statewide Crop Mapping](https://data.cnra.ca.gov/dataset/statewide-crop-mapping) shapefile. 
Attributes were then added to the polygons of this shapefile. As an input to GRAT, 
the sites layer can be a shapefile, file geodatabase, geopackage, geojson, or csv. 
ArcGIS is not needed; only the attribute table is read.

| Attribute Name | Description | Dataset / Source (if Publicly Available) |
| -- | ------ | --- |
| &nbsp; | &nbsp; | &nbsp; |
| `CROP_OFR`, `CROP_IL` | Field polygons and land use type. The land use types that are compatible with on-farm recharge are assigned to the `CROP_OFR` attribute, and those compatible with in-liue recharge are assigned to the `CROP_IL` attribute. On-farm and in-lieu recharge are not mutually exclusive; a field can be in both attributes. The land uses must match those in the crop compatibility calendars to be included in GRAT, and therefore may need to be renamed. | [Statewide Crop Mapping](https://data.cnra.ca.gov/dataset/statewide-crop-mapping) / [DWR](https://water.ca.gov/) |
| &nbsp; | &nbsp; | &nbsp; |
| `RSI` | Recharge suitability score by which fields are ranked for receiving water. In the sample dataset, zonal statistics was used to calculate the average score for each field. | [Aquifer Recharge Potential](https://data.cnra.ca.gov/dataset/dwr-basin-characterization/resource/6b4823ed-e1e6-4a91-b1c6-f88423962f90) / [DWR](https://water.ca.gov/) | 
| &nbsp; | &nbsp; | &nbsp; |
| `SAGBI_CLAS` | Suitability class for groundwater recharge based on the top 5 feet of soil. SAGBI is used by the crop compatibility calendar to determine how much water can be placed on a particular field (see below). In the sample dataset, zonal statistics was used to calculate the average numerical score for each field, and then those scores were assigned to the corresponding classes (Excellent, Good, etc.). | [Soil Agricultural Groundwater Banking Index (SAGBI)](https://casoilresource.lawr.ucdavis.edu/sagbi/) / [UC Davis Soil Resource Lab](https://casoilresource.lawr.ucdavis.edu/) |
| &nbsp; | &nbsp; | &nbsp; |
| `PRECIP_IDX` | Identifier of the precipitation grid cell covering this site. This should match to a `pid` in the precip CSVs (see below). | [Precipitation](https://data.cnra.ca.gov/dataset/ca-weather-generator-gridded-climate-pr-tmin-tmax-2023) / [Weather Generator](https://github.com/nassernajibi/WGEN-v2.0/tree/main)
| &nbsp; | &nbsp; | &nbsp; |
| `ET_Region` | Climate zones. These are used to develop the in-lieu recharge crop compatibility calendar and its multiplier (see below). | [Climate Zones](https://gis.data.ca.gov/datasets/CAEnergy::california-building-climate-zones/explore?location=37.745042%2C-120.143126%2C7) / [California Energy Commission](https://www.energy.ca.gov/) |
| &nbsp; | &nbsp; | &nbsp; |
| `GRATID` | internal unique identifier for the site | - |
| &nbsp; | &nbsp; | &nbsp; |
| `DISTRICT` | District the site belongs to | - |
| &nbsp; | &nbsp; | &nbsp; |
| `ACRES` | polygon area in acres | - |
| &nbsp; | &nbsp; | &nbsp; |
| `R_TYPE` | type of recharge at the site (basin or on-farm) | - |
| &nbsp; | &nbsp; | &nbsp; |
| `BOTTLENECK` | internal unique identifier(s) of the bottleneck(s) that restrict flow to this site. The values in this attribute should match to a `bid` in the bottlenecks CSV (see below). | - |
| &nbsp; | &nbsp; | &nbsp; |
| `WAFRSOURCE` | name(s) of the primary source(s) that can supply water to this site | - |
| &nbsp; | &nbsp; | &nbsp; |
| `WAFRSOUR_1` | name(s) of the secondary source(s) that can supply water to this site, used only after the primary sources are spent | - |
| &nbsp; | &nbsp; | &nbsp; |
| `RMA` | Recharge Management Area rank. RMAs are used to target recharge to fields for particular benefits (e.g., water supply for a disadvantaged community). The lowest rank (e.g., RMA = 1) receives water first. Within each RMA rank, fields are ranked by RSI (the field with the highest RSI receives water first). | - |
| &nbsp; | &nbsp; | &nbsp; |
| `PROJECTS` | Proposed project associated with the site (e.g., a new canal is planned that will service additional fields) | - |
| &nbsp; | &nbsp; | &nbsp; |
| `GRATID` | internal unique identifier for the site. | - |

###  CSV files

#### [Bottlenecks](https://github.com/blueraster/earth-genome-grat/blob/main/src/grat/datasets/OakValley/bottlenecks.csv)
- `bid`: Unique identifier for each bottleneck
- `name`: Bottleneck name
- `capacity_cfs`: Capacity of conveyance outside the irrigation season (acre-feet per day).
- `capacity_irr_cfs`: Capacity of conveyance for recharge during the irrigation season 
  (acre-feet per day), assuming some of the system is in use to deliver irrigation water.
- `wafrsource`: name of the WAFR source(s) this bottleneck restricts. Water from 
  any other source passes unrestricted. 

#### [Canals](https://github.com/blueraster/earth-genome-grat/blob/main/src/grat/datasets/OakValley/canals.csv)
- `District`: Water/irrigation district name
- `Volume`: Total amount of water the canal network can hold (acre-feet)
- `Seepage`: Amount of seepage from the canal network (acre-feet per day)
- `WAFRSOURCE`: The primary WAFR source(s) serving the canal network
- `WAFRSOURCE2`: The secondary WAFR source(s) serving the canal network
- `GWBASIN`: Groundwater basin name

#### CCC files
The CCCs were built for commonly grown crops in the San Joaquin Valley. The CCC files 
can be updated with local data / modifications but it is not required to run GRAT.

##### [_CCC_inlieu_](https://github.com/blueraster/earth-genome-grat/blob/main/src/grat/datasets/OakValley/CCC_inlieu.csv)
The in-lieu CCC defines how much WAFR can be placed on a 1-acre field per day for 
irrigation in lieu of groundwater pumping. It provides daily crop water demand based 
on crop evapotranspiration (ETc).

- `crop`: Crop type that is eligible to receive in-lieu recharge water
- `region`: [Climate zone](https://gis.data.ca.gov/datasets/CAEnergy::california-building-climate-zones/explore?location=37.745042%2C-120.143126%2C7)
- `dowy`: feet of water that can be applied each day of water year, starting with October 1st

##### [_CCC_inlieu_multiplier_](https://github.com/blueraster/earth-genome-grat/blob/main/src/grat/datasets/OakValley/CCC_inlieu_multiplier.csv)
The in-lieu CCC varies based on the climate condition. A ratio is applied to the 
current ETc based on the temperature change in the climate condition. The conditions 
that have the same increase in temperature will have the same ETc scaling ratio.

- `CROP_IL`: Crop type that is eligible to receive in-lieu recharge water
- `sr`: [Climate zone](https://gis.data.ca.gov/datasets/CAEnergy::california-building-climate-zones/explore?location=37.745042%2C-120.143126%2C7)
- `month`: Calendar month (1 = January)
- `t0`: Current climate conditions (no change in temperature)
- `t1`: Ratio for a climate change scenario with an increase in temperature of 1 degree Celius.
- `t2`: Ratio for a climate change scenario with an increase in temperature of 2 degrees Celius.
- `t3`: Ratio for a climate change scenario with an increase in temperature of 3 degrees Celius.
- `t4`: Ratio for a climate change scenario with an increase in temperature of 4 degrees Celius.
- `t5`: Ratio for a climate change scenario with an increase in temperature of 5 degrees Celius.

##### [_CCC_ofr_](https://github.com/blueraster/earth-genome-grat/blob/main/src/grat/datasets/OakValley/CCC_ofr.csv)
The on-farm recharge CCC is a daily schedule, based on [DWR's Integrated Water Flow Model Demand Calculator](https://water.ca.gov/Library/Modeling-and-Analysis/Modeling-Platforms/Integrated-Water-Flow-Model-Demand-Calculator), that determines how many inches of water can be 
safely applied to each soil-land use combination per day without reducing crop yields.

- `Crop`: Crop type that is compatible with on-farm recharge
- `SAGBI`: [Soil Agricultural Groundwater Banking Index (SAGBI)](https://casoilresource.lawr.ucdavis.edu/sagbi/)
- `dowy`: feet of water that can be applied each day of water year, starting with October 1st

#### [Precip_optimistic](https://github.com/blueraster/earth-genome-grat/blob/main/src/grat/datasets/OakValley/Precip_optimistic.csv), [Precip_pessimistic](https://github.com/blueraster/earth-genome-grat/blob/main/src/grat/datasets/OakValley/Precip_pessimistic.csv)
Precip_optimistic assumes a future climate with a 12.5% increase in precipitation. 
Precip_pessimistic assumes a future climate with a 12.5% decrease in precipitation.

- `WaterYear`: Water year, beginning October 1 of the previous year (e.g., water year 1969 starts on October 1, 1968).
- `Day`: Days in water year (October 1 through September 30). Day 0 is October 1.
- `pid`: Daily precipitation (mm) by precipitation grid. 

#### [WAFR_optimistic](https://github.com/blueraster/earth-genome-grat/blob/main/src/grat/datasets/OakValley/WAFR_optimistic.csv), [WAFR_pessimistic](https://github.com/blueraster/earth-genome-grat/blob/main/src/grat/datasets/OakValley/WAFR_pessimistic.csv)
WAFR_optimistic assumes a future climate with a 2 degree Celsius increase in temperature 
and a 12.5% increase in precipitation. WAFR_optimistic assumes a future climate with a 
2 degree Celsius increase in temperature and a 12.5% decrease in precipitation.

- `WaterYear`: Water year, beginning October 1 of the previous year (e.g., water year 1969 starts on October 1, 1968).
- `Day`: Days in water year (October 1 through September 30). Day 0 is October 1.
- `Folsom Lake`, `Yolo Creek`: WAFR available for each WAFR source 

