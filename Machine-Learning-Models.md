A suite of Machine Learning models built by <a href="mailto:martin.gauch@uwaterloo.ca">Martin Gauch</a> and <a href="mailto:jimmylin@uwaterloo.ca">Jimmy Lin</a> (both U of Waterloo).

### Data 

The input data used mimic the setups of several models:
1. LBRM: Lumped forcing data (independent variables) and streamflow data at 21 USACE sub-watersheds (dependent variable) ([here](https://github.com/julemai/GRIP-E/tree/master/data/neuronal_network_data/1_LBRM/))
2. GR4J-Raven-lp: Lumped forcing data (independent variables) and streamflow data at 46 sub-watersheds draining to streamflow gauges of objectives 1 and 2 (dependent variable) ([here](https://github.com/julemai/GRIP-E/tree/master/data/neuronal_network_data/2_GR4J-Raven-lp/))
3. VIC, MESH, etc.: Gridded forcing data (independent variables; sent upon request), sub-basin shape-files (to aggregate forcings to sub-watersheds) and streamflow data at 46 sub-watersheds draining to streamflow gauges of objectives 1 and 2 (dependent variable) ([here](https://github.com/julemai/GRIP-E/tree/master/data/neuronal_network_data/3_VIC/))

### Models

#### Lake Erie
##### ML-LinReg-Erie
Machine Learning model based on linear regression. 

Results for Lake Erie can be found [here](https://github.com/julemai/GRIP-E/tree/master/data/objective_1/lake-erie/model/ML-LinReg) (objective 1) and [here](https://github.com/julemai/GRIP-E/tree/master/data/objective_2/lake-erie/model/ML-LinReg) (objective 2). 

##### ML-ConvLSTM-Erie

Machine Learning model based on Convolutional Long Short Term Memory (ConvLSTM). In this kind of architecture, the model passes the previous hidden state to the next step of the sequence. Therefore holding information on previous data the network has seen before and using it to make decisions. The model is using meteorological forcings as independent variables.

1. **Not using DEM or Land Cover data**:<a name="ml-convlstm-none-erie"></a>
Results for Lake Erie can be found [here](https://github.com/julemai/GRIP-E/tree/master/data/objective_1/lake-erie/model/ML-ConvLSTM) (objective 1) and [here](https://github.com/julemai/GRIP-E/tree/master/data/objective_2/lake-erie/model/ML-ConvLSTM) (objective 2). 

2. **Using Digital Elevation Model (DEM) data** as independent variables:<a name="ml-convlstm-dem-erie"></a>
Results for Lake Erie can be found [here](https://github.com/julemai/GRIP-E/tree/master/data/objective_1/lake-erie/model/ML-ConvLSTM-DEM) (objective 1) and [here](https://github.com/julemai/GRIP-E/tree/master/data/objective_2/lake-erie/model/ML-ConvLSTM-DEM) (objective 2). 

3. **Using Land Cover data** as independent variables:<a name="ml-convlstm-lc-erie"></a>
Results for Lake Erie can be found [here](https://github.com/julemai/GRIP-E/tree/master/data/objective_1/lake-erie/model/ML-ConvLSTM-LC) (objective 1) and [here](https://github.com/julemai/GRIP-E/tree/master/data/objective_2/lake-erie/model/ML-ConvLSTM-LC) (objective 2). 

4. **Using Digital Elevation Model (DEM) and Land Cover data** as independent variables:<a name="ml-convlstm-lc-dem-erie"></a>
Results for Lake Erie can be found [here](https://github.com/julemai/GRIP-E/tree/master/data/objective_1/lake-erie/model/ML-ConvLSTM-LC-DEM) (objective 1) and [here](https://github.com/julemai/GRIP-E/tree/master/data/objective_2/lake-erie/model/ML-ConvLSTM-LC-DEM) (objective 2). 

##### ML-XGBoost-Erie

XGBoost is a sophisticated Machine Learning approach that trains gradient-boosted regression trees (GBRTs). GBRTs iteratively train _K_ regression trees _f<sub>k</sub>_ and generate an overall predictions as the sum of their outputs.

Results for Lake Erie can be found [here](https://github.com/julemai/GRIP-E/tree/master/data/objective_1/lake-erie/model/ML-XGBoost) (objective 1) and [here](https://github.com/julemai/GRIP-E/tree/master/data/objective_2/lake-erie/model/ML-XGBoost) (objective 2).

#### Great Lakes

##### ML-LSTM
In this kind of architecture, the model passes the previous hidden state to the next step of the sequence, "remembering" information on data the network has seen before and using it to make decisions. The model is using meteorological forcings and static catchment attributes (`["Area2", "Lat_outlet", "Lon_outlet", "RivSlope", "Rivlen","BasinSlope", "BkfWidth", "BkfDepth", "MeanElev", "FloodP_n", "Q_Mean", "Ch_n", "Perim_m", "Regulation"]`) as independent variables.
`Regulation` merges the information fom `Regulation` and `Reference` (`ref -> natural`, `no-ref -> regulated`) into one [one-hot-encoded](https://en.wikipedia.org/wiki/One-hot) attribute.
1. **EA-LSTM**<a name="ml-ealstm-gl"></a>
Machine Learning model derived from a Long Short Term Memory (LSTM), as described in [Kratzert et al. (2019)](https://arxiv.org/pdf/1907.08456).
2. **LSTM**<a name="ml-lstm-gl"></a>
Vanilla LSTM model. The static catchment attributes are concatenated to each daily forcing step.

##### ML-XGBoost-GL
XGBoost is a sophisticated Machine Learning approach that trains gradient-boosted regression trees (GBRTs). GBRTs iteratively train _K_ regression trees _f<sub>k</sub>_ and generate an overall predictions as the sum of their outputs. This model uses lumped forcings and and static catchment attributes (`["Area2", "Lat_outlet", "Lon_outlet", "RivSlope", "Rivlen","BasinSlope", "BkfWidth", "BkfDepth", "MeanElev", "FloodP_n", "Q_Mean", "Ch_n", "Perim_m"]`) as independent variables.


### Results

#### Lake Erie
An overview of the performance of all models is shown in the following table. All models are set up for Lake Erie following the requirements for phase 1. The models are trained on 2010 to 2012. 2013 and 2014 were NOT used for calibration of the Machine Learning models. 

| Model | Lead | Obj. 1 <br> Phase 0 | Obj. 1 <br> Phase 1 | Obj. 2 <br> Phase 0 | Obj. 2 <br> Phase 1 |
| :------------ | :--------------- | ------: | ------: | ------: | ------: |
| [ML-LinReg](#ml-linreg-erie) | Gauch | n/a | 0.46 | n/a | 0.50    |
| [ML-ConvLSTM](#ml-convlstm-none-erie) | Gauch | n/a | 0.67 | n/a | 0.67 |
| [ML-ConvLSTM<br>with DEM](#ml-convlstm-dem-erie) | Gauch | n/a | 0.67 | n/a | 0.68 |
| [ML-ConvLSTM<br>with LC](#ml-convlstm-lc-erie) | Gauch | n/a | 0.64 | n/a | 0.65 |
| [ML-ConvLSTM<br>with LC+DEM](#ml-convlstm-lc-dem-erie) | Gauch | n/a | 0.66 | n/a | 0.69 |
| [ML-XGBoost](#ml-xgboost-erie) | Gauch | n/a | 0.70 | n/a | 0.71 |

#### Great Lakes

| Model | Lead | Obj. 1 <br> Calibr. | Obj. 1 <br> Valid. (temp.) | Obj. 1 <br> Valid. (spat.) | Obj. 2 <br> Calibr. | Obj. 2 <br> Valid. (temp.) | Obj. 2 <br> Valid. (spat.) |
| :-------------------------- | :---- | ---: | ---: | ---: | ---: | ---: | ---: |
| [ML-EA-LSTM](#ml-ealstm-gl) | Gauch | 0.86 | 0.58 | 0.51 | 0.84 | 0.55 | 0.36 |
| [ML-LSTM](#ml-lstm-gl)      | Gauch | 0.89 | 0.56 | 0.49 | 0.88 | 0.55 | 0.37 |
| [ML-XGBoost](#ml-xgboost)   | Gauch | 0.43 | 0.40 | 0.37 | 0.39 | 0.34 | 0.27 |


### Literature

Some interesting publications on this topic are:

* Best (2015): _"The Plumbing of Land Surface Models: Benchmarking Model Performance"_ comparing several Land-Surface models demonstrating that regression models outperform all of them (<a href="https://github.com/julemai/GRIP-E/tree/master/literature/ANN/Best_2015_The_Plumbing_of_Land_Surface_Models_Benchmarking_Model_Performance.pdf" download="Best_2015_The_Plumbing_of_Land_Surface_Models_Benchmarking_Model_Performance.pdf">pdf</a>)
* Papacharalampous & Tyralis (2018): _"Evaluation of random forests and Prophet for daily streamflow forecasting"_
 comparing different ANN methods for streamflow forecasting (<a href="https://github.com/julemai/GRIP-E/tree/master/literature/ANN/Papacharalampous_2018_Evaluation_of_random_forests_and_Prophet_for_daily.pdf" download="Papacharalampous_2018_Evaluation_of_random_forests_and_Prophet_for_daily.pdf">pdf</a>)
* Shen et al. (2018): _"HESS Opinions: Incubating deep-learning-powered hydrologic science advances as a community"_ Hydrol. Earth Syst. Sci., 22, 5639-5656 (<a href="https://github.com/julemai/GRIP-E/tree/master/literature/ANN/Shen_2018_Incubating_deep-learning-powered_hydrologic_science_advances_as_a_community.pdf" download="Shen_2018_Incubating_deep-learning-powered_hydrologic_science_advances_as_a_community.pdf">pdf</a>)
* Kratzert et al. (2019): _"Benchmarking a Catchment-Aware Long Short-Term Memory Network (LSTM) for Large-Scale Hydrological Modeling"_, Hydrol. Earth Syst. Sci. Discuss., [doi](https://doi.org/10.5194/hess-2019-368), in review, 2019. (<a href="https://github.com/julemai/GRIP-E/tree/master/literature/ANN/Kratzert_2019_Benchmarking_a_Catchment-Aware_Long_Short-Term_Mem.pdf" download="Kratzert_2019_Benchmarking_a_Catchment-Aware_Long_Short-Term_Mem.pdf">pdf</a>)
* Feel free to add...