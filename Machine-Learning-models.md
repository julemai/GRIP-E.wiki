A suite of Machine Learning models are built by <a href="mailto:martin.gauch@uwaterloo.ca">Martin Gauch</a> and <a href="mailto:jimmylin@uwaterloo.ca">Jimmy Lin</a> (both U of Waterloo).

### Data 

The input data used mimic the setups of several models:
1. LBRM: Lumped forcing data (independent variables) and streamflow data at 21 USACE sub-watersheds (dependent variable) ([here](https://github.com/julemai/GRIP-E/tree/master/data/neuronal_network_data/1_LBRM/))
2. GR4J-Raven-lp: Lumped forcing data (independent variables) and streamflow data at 46 sub-watersheds draining to streamflow gauges of objectives 1 and 2 (dependent variable) ([here](https://github.com/julemai/GRIP-E/tree/master/data/neuronal_network_data/2_GR4J-Raven-lp/))
3. VIC, MESH, etc.: Gridded forcing data (independent variables; sent upon request), sub-basin shape-files (to aggregate forcings to sub-watersheds) and streamflow data at 46 sub-watersheds draining to streamflow gauges of objectives 1 and 2 (dependent variable) ([here](https://github.com/julemai/GRIP-E/tree/master/data/neuronal_network_data/3_VIC/))

### Models

#### ML-LinReg

Machine Learning model based on linear regression. 

Results for Lake Erie are can be found [here](https://github.com/julemai/GRIP-E/tree/master/data/objective_1/lake-erie/model/ML-LinReg) (objective 1) and [here](https://github.com/julemai/GRIP-E/tree/master/data/objective_2/lake-erie/model/ML-LinReg) (objective 2). 

#### ML-ConvLSTM-wo-LC

Machine Learning model based on Convolutional Long Short Term Memory (ConvLSTM). In this kind of architecture, the model passes the previous hidden state to the next step of the sequence. Therefore holding information on previous data the network has seen before and using it to make decisions. The model is using no land cover information (wo-LC); only meteorological forcings are used as independent variables.

Results are pending.

#### ML-ConvLSTM-w-LC

Machine Learning model based on Convolutional Long Short Term Memory (ConvLSTM). In this kind of architecture, the model passes the previous hidden state to the next step of the sequence. Therefore holding information on previous data the network has seen before and using it to make decisions. The model is using besides meteorological forcings also land cover (w-LC) information.

Results for Lake Erie are can be found [here](https://github.com/julemai/GRIP-E/tree/master/data/objective_1/lake-erie/model/ML-ConvLSTM-w-LC) (objective 1) and [here](https://github.com/julemai/GRIP-E/tree/master/data/objective_2/lake-erie/model/ML-ConvLSTM-w-LC) (objective 2). 

#### ML-XGBoost

XGBoost is a sophisticated Machine Learning approach that trains gradient-boosted regression trees (GBRTs). GBRTs iteratively train _K_ regression trees _f<sub>k</sub>_ and generate an overall predictions as the sum of their outputs.

Results are pending.

### Literature

Some interesting publications on this topic are:

* Best (2015): _"The Plumbing of Land Surface Models: Benchmarking Model Performance"_ comparing several Land-Surface models demonstrating that regression models outperform all of them (<a href="https://github.com/julemai/GRIP-E/tree/master/literature/ANN/Best_2015_The_Plumbing_of_Land_Surface_Models_Benchmarking_Model_Performance.pdf" download="Best_2015_The_Plumbing_of_Land_Surface_Models_Benchmarking_Model_Performance.pdf">pdf</a>)
* Papacharalampous & Tyralis (2018): _"Evaluation of random forests and Prophet for daily streamflow forecasting"_
 comparing different ANN methods for streamflow forecasting (<a href="https://github.com/julemai/GRIP-E/tree/master/literature/ANN/Papacharalampous_2018_Evaluation_of_random_forests_and_Prophet_for_daily.pdf" download="Papacharalampous_2018_Evaluation_of_random_forests_and_Prophet_for_daily.pdf">pdf</a>)
* Shen et al. (2018): _"HESS Opinions: Incubating deep-learning-powered hydrologic science advances as a community"_ Hydrol. Earth Syst. Sci., 22, 5639-5656 (<a href="https://github.com/julemai/GRIP-E/tree/master/literature/ANN/Shen_2018_Incubating_deep-learning-powered_hydrologic_science_advances_as_a_community.pdf" download="Shen_2018_Incubating_deep-learning-powered_hydrologic_science_advances_as_a_community.pdf">pdf</a>)
* Feel free to add...