# Great Lakes Runoff Inter-comparison Project for Lake Erie

This is the project documentation of the model inter-comparison project for Lake Erie.

## Aim of the project

The main scopes of the GRIP-E project are:
* Develop strategies to handle cross-border issues of available data and develop unifying approaches
* Test operational applicability of different models
* Identify respective strengths of models, i.e., learning which models perform best under certain conditions
* Generating multi-model ensembles to quantify uncertainty of model outputs

## Models and Partners

There are several models participating in the model inter comparison. The setup is made such that models can be added easily as long as they are setup with the below mentioned input data over the modelling domain. Details on the models can be found [here](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners).

## Datasets

The modelling domain is set as specified by the Great Lakes Aquatic Habitat Framework ([GLAHF](https://www.glahf.org/data/)). The intention of the GRIP-E project is to setup the models with as many common datasets as possible. Inputs and setups shared between the models are the digital elevation model (DEM), the soil data taken from the FAO Harmonized World Soil Database and the land use from 2010 (Landsat, 30m) from the Commission for Environmental Cooperation ([CEC](http://www.cec.org/tools-and-resources/map-files/land-cover-2010-landsat-30m)). Details can be found [here](https://github.com/julemai/GRIP-E/wiki/Datasets).

## Scripts

One main contribution of the GRIP-E project is to develop scripts that convert the different input data into the file format the different models require them. These scripts can generically used for each domain and are not specific to Lake Erie. The scripts are all coded in Python and hence are platform-independent and open-source. Details can be found [here](https://github.com/julemai/GRIP-E/wiki/Scripts).