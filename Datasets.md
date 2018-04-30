## Modelling domain

We used the modelling domain of Lake Erie as specified by the Great Lakes Aquatic Habitat Framework ([GLAHF](https://www.glahf.org)). It the domain is shown in the figure below. It is a ??? km<sup>2</sup> domain including the lake area and ??? km<sup>2</sup> excluding all the water bodies.

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/shapes_great-lakes.png" width="50%" height="50%" />
    </p>
    <font size="2">
    <figcaption width="50%"> <b>Figure 1</b>: The location of the five color-coded Great Lakes (red: Lake Erie, dark-orange: Lake Huron, orange: Lake Michigan, light-orange: Lake Ontario, yellow: Lake Superior) as (a) an overview and (b) a close-up. (c) This study focuses on the domain of Lake Erie. (d) The domain of Lake Erie is cropped from the reforecast dataset provided by ECCC- CMC (Gasset et al., 2017, in prep.). The last panel shows the temperature (TT 40m) of a randomly selected time step (2012-01-01 12:00 UTC noon).
    </figcaption>
    </font>
</figure>

## Static inputs

### Digital elevation model

**Under discussion between Hongren Shen and Lacey Mason...**
Either 90m DEM consistent across US and Canadian border or 30m DEM which is inconsistent across national borders.

FIGURE

### Soil data

We took the FAO Harmonized World Soil Database v1.2 as our soil data source. 
As their [website](http://webarchive.iiasa.ac.at/Research/LUC/External-World-soil-database/HTML/) states:

_The HWSD is a 30 arc-second raster database with over 16000 different soil mapping units that combines existing regional and national updates of soil information worldwide (SOTER, ESD, Soil Map of China, WISE) with the information contained within the 1:5,000,000 scale FAO-UNESCO Soil Map of the World (FAO, 19711981)._

FIGURE

### Land use data

The land use data set is the Landsat dataset from 2010 that can be downloaded [here](http://www.cec.org/tools-and-resources/map-files/land-cover-2010-landsat-30m). It has a 30m spatial resolution. As their website states:

_This map of North American land cover at a spatial resolution of 30 meters provides a harmonized view of the physical cover of Earth's surface across the continent based on 2010 Landsat satellite imagery. Nineteen Level II land cover classes were defined using the Land Cover Classification System (LCCS) standard developed by the Food and Agriculture Organization (FAO) of United Nations._

FIGURE

## Meteorologic forcings