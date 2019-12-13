Content:
1. [Modelling
domain](https://github.com/julemai/GRIP-E/wiki/Datasets#modelling-domain)
2. [Digital elevation model](https://github.com/julemai/GRIP-E/wiki/Datasets#digital-elevation-model)
3. [Flow direction and accumulation](https://github.com/julemai/GRIP-E/wiki/Datasets#flow-direction-and-accumulation)
4. [Soil data](https://github.com/julemai/GRIP-E/wiki/Datasets#soil-data)
5. [Groundwater table depth](https://github.com/julemai/GRIP-E/wiki/Datasets#groundwater-table-depth-data)
6. [Land cover data](https://github.com/julemai/GRIP-E/wiki/Datasets#land-cover-data)
7. [Meteorologic forcings](https://github.com/julemai/GRIP-E/wiki/Datasets#meteorologic-forcings)
8. [Data to calibrate and validate models](https://github.com/julemai/GRIP-E/wiki/Datasets#data-to-calibrate-and-validate-models)
   * [Objective 1](#objective-1-modelling-every-location-of-lake-erie-watershed-naturalized-monitoring-points): Low-human impact watersheds
     * [Lake Erie](#lake-erie-domain) domain including Lake St Clair 
     * [Great Lakes](#great-lakes-domain) domain including Ottawa River
   * [Objective 2](#objective-2-modelling-only-inflows-to-lake-erie-watershed): Watersheds draining into most downstream gauge stations
     * [Lake Erie](#lake-erie-domain-1) domain including Lake St Clair 
     * [Great Lakes](#great-lakes-domain-1) domain including Ottawa River
   * [Objective 3](#objective-3-monthly-inflows-and-net-basin-supplies): Lake inflows and net basin supply
     * [Lake Erie](#lake-erie-domain-2) domain including Lake St Clair 
     * [Great Lakes](#great-lakes-domain-2) domain including Ottawa River

## Modelling domain

We used the modelling domain of Lake Erie as specified by the Great Lakes Aquatic Habitat Framework ([GLAHF](https://www.glahf.org)). It the domain is shown in the figure below. It is a 103,666 km<sup>2</sup> domain including the lake area and 76,352 km<sup>2</sup> excluding all the water bodies.

The shape files for the Great Lakes Basin (incl. Ottawa River and St Lawrence River) were provided by <a href="mailto:frank.seglenieks@canada.ca">Frank Seglenieks</a> (ECCC).

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/shapes_lake-erie_cities_rivers.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 1</b>: The modelling domain of the Lake Erie watershed is displayed in grey together with major cities.
    </figcaption>
    </font>
</figure>



<br>There are several shape files available for your convenience [here](https://github.com/julemai/GRIP-E/tree/master/data/shapefiles).
1. Shapefile of whole modeling domain (1 shape: land and lake together) <br> 
   Lake Erie: <a href="https://github.com/julemai/GRIP-E/blob/master/data/shapefiles/1_LEB_boundary_mainland+lake.zip" download="1_LEB_boundary_mainland+lake.zip">data/shapefiles/1_LEB_boundary_mainland+lake.zip</a> <br> 
   Great Lakes: <a href="https://github.com/julemai/GRIP-E/blob/master/data/shapefiles/1_GLB_boundary_mainland+lake.zip" download="1_GLB_boundary_mainland+lake.zip">data/shapefiles/1_GLB_boundary_mainland+lake.zip</a>
2. Shapefile of only land area (2 shapes: land split into US and Canadian portion) <br>
   Lake Erie: <a href="https://github.com/julemai/GRIP-E/blob/master/data/shapefiles/2_LEB_boundary_mainland_only.zip" download="2_LEB_boundary_mainland_only.zip">data/shapefiles/2_LEB_boundary_mainland_only.zip</a> <br> 
   Great Lakes: <a href="https://github.com/julemai/GRIP-E/blob/master/data/shapefiles/2_GLB_boundary_mainland_only.zip" download="2_GLB_boundary_mainland_only.zip">data/shapefiles/2_GLB_boundary_mainland_only.zip</a>
3. Shapefile of only lake area (1 shape: Lake Erie and St. Clair combined) <br> 
   Lake Erie: <a href="https://github.com/julemai/GRIP-E/blob/master/data/shapefiles/3_LEB_boundary_lake_only.zip" download="3_LEB_boundary_lake_only.zip">data/shapefiles/3_LEB_boundary_lake_only.zip</a> <br> 
   Great Lakes: <a href="https://github.com/julemai/GRIP-E/blob/master/data/shapefiles/3_GLB_boundary_lake_only.zip" download="3_GLB_boundary_lake_only.zip">data/shapefiles/3_GLB_boundary_lake_only.zip</a>
4. Shapefile of subwatersheds (621 shapes: 621 subwatersheds) <br>
   Lake Erie: <a href="https://github.com/julemai/GRIP-E/blob/master/data/shapefiles/4_LEB_boundary_subwatershed.zip" download="4_LEB_boundary_subwatershed.zip">data/shapefiles/4_LEB_boundary_subwatershed.zip</a>

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/plot_shapes_lake-erie_github.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 2</b>: The visualization of the four shape files available in the data directory. Different coloured domain indicated separate shapes within one file. The title of each subplot indicates the filename.
    </figcaption>
    </font>
</figure>

<div class="paragraph"><p><br>
<br></p></div>

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/shapes_great-lakes-st-lawrence_rdrs.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 3</b>: The visualization of the (a) Lake Erie watershed and (b) the forcing data over Lake Erie watershed as well as for the (c) whole Great Lakes watershed (incl. Ottawa River and St. Lawrence River) and (d) the forcing data over this domain. The forcing data are both precipitation for one point in time (Jan 1, 2012 6pm UTC). See section on "Meteorologic forcings" for details.
    </figcaption>
    </font>
</figure>


## Digital elevation model

We used the conditioned SRTM Digital Elevation Model (DEM) from <a href="https://hydrosheds.cr.usgs.gov/index.php"> HydroSHEDS</a>. 

### Common dataset
This dataset is used for all models for Phase 2 and onwards.

The HydroSHEDS DEM has a 3'' resolution which corresponds to about 90 m at the equator. The data can be downloaded [here](https://hydrosheds.cr.usgs.gov/dataavail.php). A documentation can be found [here](https://hydrosheds.cr.usgs.gov/webappcontent/HydroSHEDS_TechDoc_v10.pdf). Data for the Lake Erie Basin are available on GitHub in Esri raster format and NetCDF on a regular lat-lon grid for the domain of latitudes between (40.00041580200195, 44.99958419799805) [degrees north] and longitudes between (-85.99958038330078,-77.00041961669922) [degrees east].

### Individual dataset 

This dataset is used for VIC, VIC-GRU, HYPE, GR4J-lp, and GR4J-sd in Phase 0 and 1.

The HydroSHEDS DEM also has a 15'' resolution which corresponds to about 500 m at the equator. This dataset is upscaled hydrologically consistent from the 5'' dataset. Hence, they basically count as the same dataset at different resolutions.
Data are available on GitHub in Esri raster format and NetCDF on a regular lat-lon grid for the domain of latitudes between (40.381248474121094, 44.23125076293945) [degrees north] and longitudes between (-85.32765197753906,-78.27348327636719) [degrees east].

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/plot_arcgis-rasterdata_lake-erie_dem.png" width="50%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 4</b>: The Digital Elevation Model used in this study highlighting the Lake Erie watershed modelling domain.<br>
    </figcaption>
    </font>
</figure>

## Flow direction and accumulation

The above mentioned DEM was used to derive the flow direction and accumulation with ArcGIS. 

### Common dataset
This dataset is used for all models for Phase 2 and onwards.

The 3'' data for the Lake Erie basin are available on GitHub in Esri raster format and NetCDF on a regular lat-lon grid for the domain of latitudes between (40.00041580200195, 44.99958419799805) [degrees north] and longitudes between (-85.99958038330078,-77.00041961669922) [degrees east].

### Individual dataset 

This dataset is used for VIC, VIC-GRU, HYPE, GR4J-lp, and GR4J-sd in Phase 0 and 1.

The 15'' data for the Lake Erie Basin are available on GitHub in Esri raster format and NetCDF on a regular lat-lon grid for the domain of latitudes between (40.381248474121094, 44.23125076293945) [degrees north] and longitudes between (-85.32765197753906,-78.27348327636719) [degrees east].

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/plot_arcgis-rasterdata_lake-erie_flowdir.png" width="45%" height="45%" />
    <img src="https://github.com/julemai/GRIP-E/wiki/images/plot_arcgis-rasterdata_lake-erie_flowacc.png" width="45%" height="45%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 5</b>: The ArcGIS derived flow direction (left) and flow accumulation (right) used in this study highlighting the Lake Erie watershed modelling domain.<br>
    </figcaption>
    </font>
</figure>

## Soil data

### Common dataset

This dataset is used for all models for Phase 2 and onwards.

As a common soil dataset for all models we used the Global Soil Dataset for Earth System Models (GSDE) (30'' ~ 1km) containing 8 layers of soil to a depth of 2.3m. The data can be downloaded [here](http://globalchange.bnu.edu.cn/research/soilw). A publication of this product is available [here](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1002/2013MS000293). It contains also a comparison of the HWSD and GSDE (see Figures 4 to 6).

### Individual dataset

This dataset is used for VIC, VIC-GRU, and HYPE in Phase 0 and 1.

These models took the FAO Harmonized World Soil Database (<a href="http://www.fao.org/soils-portal/soil-survey/soil-maps-and-databases/harmonized-world-soil-database-v12/en/">HWSD</a>) v1.2 as our soil database. This data are at a 30'' resolution which corresponds to about 1km at the equator. Data are available for the Lake Erie Basin on GitHub in Esri raster format and NetCDF on a regular lat-lon grid for the domain of latitudes between (40.00416564941406,44.99583435058594) [degrees north] and longitudes between (-85.99583435058594,-77.00416564941406) [degrees east].

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/plot_arcgis-rasterdata_lake-erie_soil.png" width="50%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 6</b>: The soil classes based on the Harmonized World Soil Database are shown highlighting the Lake Erie watershed modelling domain.<br>
    </figcaption>
    </font>
</figure>

## Groundwater table depth data

### Common dataset

This dataset is used for all models for Phase 2 and onwards. However, currently only HYPE is using this data.

As the common dataset for groundwater table depths we used the Global patterns of groundwater table depth (30'' ≈ 1 km) distributed by GLOWASIS at Deltares as download [here](https://glowasis.deltares.nl/thredds/catalog/opendap/opendap/Equilibrium_Water_Table/catalog.html). A documentation can be found in a publication by Fan et al. (2013) [here](https://doi.org/10.1126/science.1229881). Provided information are average of observed values at well sites and simulated water table depth at 30'' and 0.25° resolution.

## Land cover data

### Common dataset

This dataset is used for all models for Phase 2 and onwards.

As a common landcover dataset for all models we used the NALCMS product including 19 land cover classes for North America (30m, Landsat, 2010 from Mexico and Canada, 2011 for U.S.). The data can be downloaded [here](http://www.cec.org/sites/default/files/Atlas/Files/2010nalcms30m/na_landcover_2010_30m.rar) and a documentation can be found [here](http://www.cec.org/tools-and-resources/map-files/land-cover-2010-landsat-30m).

### Individual dataset

This dataset is used for VIC in Phase 0 and 1.

The land cover classes were derived from the MODIS/Terra+Aqua Land Cover Type Yearly L3 Global 500m SIN Grid V006 (MCD12Q1_006) provided by the <a href="https://lpdaac.usgs.gov/news/release-modis-version-6-land-cover-dynamics-data-product/">USGS</a>. This global product has a 500 m resolution. Only the data images of 2016 have been used for the initial land cover parametrization. Data are available for Lake Erie basin on GitHub in Esri raster format and NetCDF on a regular lat-lon grid for the domain of latitudes between (40.00264358520508,44.996395111083984) [degrees north] and longitudes between (-85.99735260009766,-77.0043716430664) [degrees east].

Hongren Shen (Waterloo) did a rough comparison among the MODIS land cover data set and other similar products, such as  GlobCover 2009, NALCMS 2010, UMD land cover 1990s, and GLAHF 2011-2012. The main reason why he has decided to use MODIS are two as follows:
1. Acceptable spatial resolutions and it is the latest product, which makes it potentially available if we want to extend our study to the nearest years.
2. MODIS provides six land cover classification schemes, making it versatile in parameterization procedures.

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/plot_arcgis-rasterdata_lake-erie_landcover.png" width="50%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 7</b>: The land cover classes based on a 500m resolved MODIS product.<br>
    </figcaption>
    </font>
</figure>

## Meteorologic forcings

The dataset we use here is the regional deterministic reforecast system (RDRS) product. To this date this dataset is unpublished and we ask everybody to keep the dataset **confidential**. In case you want to share the data please contact <a href="vincent.fortin@canada.ca">Vincent Fortin</a> and <a href="nicolas.gasset@canada.ca">Nicolas Gasset</a> at ECCC.

The data have an hourly temporal resolution and a spatial resolution of about 15 km. It is available for the 5 years of 2010 to 2014. The dataset originally covers North and Central America. The domain of Lake Erie was cropped for this project. Data are available as NetCDF on a rotated lat-lon grid for the domain of latitudes between (38.91452407836914,45.38602828979492) [degrees north] and longitudes between (-85.86407470703125,-77.44696044921875) [degrees east]. The variables available in the dataset are:

Variable          | Var.<br>name    | Long name                                     | Unit               | Level
:---------------  | :-------------- | :-------------------------------------------- | :----------------- | :---
Precipitation Rate        | PR0     | Quantity of precipitation                     | [m]                | SFC 
Air Temperature           | TT      | Air temperature                               | [°C]               | 40m 
Inc. Shortwave Radiation  | FB      | Downward solar flux                           | [W/m<sup>2</sup>]  | SFC 
Inc. Longwave Radiation   | FI      | Surface inc. infrared flux                    | [W/m<sup>2</sup>]  | SFC 
Atmospheric Pressure      | P0      | Surface pressure                              | [mb]               | SFC 
Specific Humidity         | HU      | Specific humidity                             | [kg/kg]            | 40m
Wind Components           | UU,VV   | U/V-component of wind<br>(along grid X/Y)        | [kts]              | 40m 
Corrected Wind Components | UUC,VVC | U/V-component of wind<br>(along W-E/S-N direct.) | [kts]              | 40m 
Wind Speed                | UVC     | Wind Modulus                                  | [kts]              | 40m 
Wind Direction            | WDC     | Meteorol. wind direction                      | [degree]           | 40m 

The full details of the product are available as a <a href="https://github.com/julemai/GRIP-E/wiki/data/doc_RDRS.pdf" download="documentation_RDRS.pdf">PDF</a>.

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/shapes_lake-erie_two_RDRS_variables.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 8</b>: The domain of Lake Erie is cropped from the reforecast dataset provided by ECCC- CMC (Gasset et al., 2017, in prep.). The panel (a) shows the temperature (TT 40m) and panel (b) shows the precipitation (PR0_SFC) of a randomly selected time step (2012-01-01 12:00 UTC noon).<br>
    </figcaption>
    </font>
</figure>

## Data to calibrate and validate models

### Objective 1: Modelling Every Location of Lake Erie Watershed (naturalized monitoring points)

#### Lake Erie domain
[Objective #1](https://github.com/julemai/GRIP-E/wiki/Objectives#objective-1-modelling-every-location-of-lake-erie-watershed-naturalized-monitoring-points) used only stations monitoring daily discharge of naturalized watersheds. This is in total 15 Canadian and 13 US American stations (<a href="https://github.com/julemai/GRIP-E/blob/master/data/objective_1/lake-erie/gauge_info.csv">gauge info</a>). 

The data are available in the raw data format (<a href="https://github.com/julemai/GRIP-E/blob/master/data/objective_1/lake-erie/csv">csv/txt</a>) and in <a href="https://github.com/julemai/GRIP-E/blob/master/data/objective_1/lake-erie/netcdf">NetCDF</a> format. The latter one includes a conversion of all data into [m<sup>3</sup>/s] and a merging of all data and their metadata into one single NetCDF file.

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/lake-erie_objective_1_daily_all_gauges.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 9</b>: Daily discharge data for all gauging stations of Lake Erie watershed including Lake St Clair of objective #1 for the period of 2010 to 2014 (GRIP-E study).
    </figcaption>
    </font>
</figure>

#### Great Lakes domain
[Objective #1](https://github.com/julemai/GRIP-E/wiki/Objectives#objective-1-modelling-every-location-of-lake-erie-watershed-naturalized-monitoring-points) used only stations monitoring daily discharge of naturalized watersheds. This is in total 66 streamflow gauge stations that can be used for model calibration (<a href="https://github.com/julemai/GRIP-E/blob/master/data/objective_1/great-lakes/gauge_info.csv">gauge info</a>). Another 33 gauge stations have been saved for validation. The meta-data can be found in the (<a href="https://github.com/julemai/GRIP-E/blob/master/data/objective_1/great-lakes/gauge_info.csv">gauge info</a>); the data are not made available yet.

The data are available in the raw data format (<a href="https://github.com/julemai/GRIP-E/blob/master/data/objective_1/great-lakes/csv">csv/txt</a>) and in <a href="https://github.com/julemai/GRIP-E/blob/master/data/objective_1/great-lakes/netcdf">NetCDF</a> format. The latter one includes a conversion of all data into [m<sup>3</sup>/s] and a merging of all data and their metadata into one single NetCDF file.

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/great-lakes_objective_1_daily_all_gauges.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 10</b>: Daily discharge data of 66 streamflow gauge stations within the Great Lakes watershed including Ottawa River for calibration of objective #1 (GRIP-GL study). Only the period of 2010 to 2014 is plotted although data are available for 2000 to 2017. 
    </figcaption>
    </font>
</figure>

### Objective 2: Modelling only inflows to Lake Erie watershed

#### Lake Erie domain
[Objective #2](https://github.com/julemai/GRIP-E/wiki/Objectives#objective-2-modelling-only-inflows-to-lake-erie-watershed) is focussing only on getting the inflows to Lake Erie correct. Therefore stations of either naturalized or managed watersheds are used. Only the most downstream gauging stations are considered here. This is 10 Canadian and 21 US American stations (<a href="https://github.com/julemai/GRIP-E/blob/master/data/objective_2/lake-erie/gauge_info.csv">gauge info</a>).

The data are available in the raw data format (<a href="https://github.com/julemai/GRIP-E/blob/master/data/objective_2/lake-erie/csv">csv/txt</a>) and in <a href="https://github.com/julemai/GRIP-E/blob/master/data/objective_2/lake-erie/netcdf">NetCDF</a> format. The latter one includes a conversion of all data into [m<sup>3</sup>/s] and a merging of all data and their metadata into one single NetCDF file.

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/lake-erie_objective_2_daily_all_gauges.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 11</b>: Daily discharge data for all gauging stations of objective #2 for the period of 2010 to 2014.
    </figcaption>
    </font>
</figure>

#### Great Lakes domain
[Objective #2](https://github.com/julemai/GRIP-E/wiki/Objectives#objective-2-modelling-every-location-of-lake-erie-watershed-naturalized-monitoring-points) used most downstream gauge stations. This is in total 104 streamflow gauge stations that can be used for model calibration (<a href="https://github.com/julemai/GRIP-E/blob/master/data/objective_2/great-lakes/gauge_info.csv">gauge info</a>). Another 52 gauge stations have been saved for validation. The meta-data can be found in the (<a href="https://github.com/julemai/GRIP-E/blob/master/data/objective_2/great-lakes/gauge_info.csv">gauge info</a>); the data are not made available yet.

The data are available in the raw data format (<a href="https://github.com/julemai/GRIP-E/blob/master/data/objective_2/great-lakes/csv">csv/txt</a>) and in <a href="https://github.com/julemai/GRIP-E/blob/master/data/objective_2/great-lakes/netcdf">NetCDF</a> format. The latter one includes a conversion of all data into [m<sup>3</sup>/s] and a merging of all data and their metadata into one single NetCDF file.

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/great-lakes_objective_2_daily_all_gauges.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 12</b>: Daily discharge data of 104 streamflow gauge stations within the Great Lakes watershed including Ottawa River for calibration of objective #2 (GRIP-GL study). Only the period of 2010 to 2014 is plotted although data are available for 2000 to 2017. 
    </figcaption>
    </font>
</figure>

### Objective 3: Monthly inflows and net basin supplies

#### Inflows and NBS to Lake Erie and Lake St. Clair
The monthly inflow and net basin supply data were provided by <a href="mailto:joeseph@umich.edu">Joeseph Smith</a> (University of Michigan). They can be found <a href="https://github.com/julemai/GRIP-E/tree/master/data/lake-erie/objective_3"> here</a>. The data are used for modelling [objective #3](https://github.com/julemai/GRIP-E/wiki/Objectives#objective-3-modelling-inflows-and-net-basin-supply-to-lake-erie-and-st-clair). The description of the post processing of the data received from Joeseph can also be found there.

Two types of data are provided: 
1. The 3000 individual MCMC samples describing the posterior distribution of the inflows and net basin supply (NBS) and 
2. The summary statistics, i.e. median, 2.5 and 97.5 percentile, derived from those samples.

The latter files are all much smaller than the files containing all samples.

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/data_monthly_nbs_inflows_samples.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 13</b>: 3000 MCMC samples of posterior distributions of net basin supply (NBS) and inflow to Lake Erie and Lake St. Clair. The monthly data are covering the time period from January 1950 to December 2015.
    </figcaption>
    </font>
</figure>

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/data_monthly_nbs_inflows_summary.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 14</b>: The summary statistics (median, 2.5 percentile and 97.5 percentile) of the 3000 MCMC samples of posterior distributions of net basin supply (NBS) and inflow to Lake Erie and Lake St. Clair. The monthly data are covering the time period from January 1950 to December 2015.
    </figcaption>
    </font>
</figure>

#### Inflows and NBS to all Great Lakes

Not processed yet.