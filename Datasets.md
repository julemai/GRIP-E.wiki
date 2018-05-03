## Modelling domain

We used the modelling domain of Lake Erie as specified by the Great Lakes Aquatic Habitat Framework ([GLAHF](https://www.glahf.org)). It the domain is shown in the figure below. It is a 103,666 km<sup>2</sup> domain including the lake area and 76,352 km<sup>2</sup> excluding all the water bodies.

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/shapes_great-lakes.png" width="50%" height="50%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 1</b>: The location of the five color-coded Great Lakes (red: Lake Erie, dark-orange: Lake Huron, orange: Lake Michigan, light-orange: Lake Ontario, yellow: Lake Superior) as (a) an overview and (b) a close-up. (c) This study focuses on the domain of Lake Erie. (d) The domain of Lake Erie is cropped from the reforecast dataset provided by ECCC- CMC (Gasset et al., 2017, in prep.). The last panel shows the temperature (TT 40m) of a randomly selected time step (2012-01-01 12:00 UTC noon).
    </figcaption>
    </font>
</figure>

## Digital elevation model

**Under discussion between Hongren Shen and Lacey Mason...**
Either 90m DEM consistent across US and Canadian border or 30m DEM which is inconsistent across national borders.

FIGURE

## Flow direction and accumulation

The flow direction and accumulation are derived using the above mentioned DEM using ArcGIS... Hongren, do you have a script for that?

FIGURE

## Soil data

We took the FAO Harmonized World Soil Database (HWSD) v1.2 as our soil data source. 
As their [website](http://webarchive.iiasa.ac.at/Research/LUC/External-World-soil-database/HTML/) states:

> The HWSD is a 30 arc-second raster database with over 16000 different soil mapping units that combines existing regional and national updates of soil information worldwide (SOTER, ESD, Soil Map of China, WISE) with the information contained within the 1:5,000,000 scale FAO-UNESCO Soil Map of the World (FAO, 19711981).

FIGURE

## Land use data

The land use data set is the Landsat dataset from 2010 that can be downloaded [here](http://www.cec.org/tools-and-resources/map-files/land-cover-2010-landsat-30m). It has a 30 m spatial resolution. As their website states:

> This map of North American land cover at a spatial resolution of 30 meters provides a harmonized view of the physical cover of Earth's surface across the continent based on 2010 Landsat satellite imagery. Nineteen Level II land cover classes were defined using the Land Cover Classification System (LCCS) standard developed by the Food and Agriculture Organization (FAO) of United Nations.

FIGURE

## Meteorologic forcings

The dataset we use here is the regional deterministic reforecast system (RDRS) product. To this date this dataset is unpublished and we ask everybody to keep the dataset **confidential**. In case you want to share the data please contact <a href="vincent.fortin@canada.ca">Vincent Fortin</a> and <a href="nicolas.gasset@canada.ca">Nicolas Gasset</a> at ECCC.

The data have an hourly temporal resolution and a spatial resolution of about 15 km. It is available for the 5 years of 2010 to 2014. The dataset originally covers North and Central America. The domain of Lake Erie was cropped for this project. The variables available in the dataset are:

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