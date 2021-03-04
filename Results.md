The model inter-comparison for the participating models after phase 1 (post-calibration) are shown below. The models and gauges are sorted such that patterns in performance can be seen more easily. A hierarchical clustering algorithm for the sorting. 

### Overview 
The following table gives an overview over the two phases of the project:
* Phase 0: default model run over Lake Erie using individual datasets (only meteorology is shared)
* Phase 1: automatically calibrated model run over Lake Erie using individual datasets (only meteorology is shared)
* Phase 2: model setup over Great Lakes using common dataset (meteorology and geophysical datasets are shared) [currently running]

and the two objectives of the project:
* Objective 1: gauges with low-human impact drainage area
* Objective 2: most downstream gauges. 

Major improvements of all models were achieved by the automatic calibration. All **models calibrated at individual gauges** (single; e.g., GR4J, LBRM, mHM-Waterloo) **outperform the models that are calibrated at all _N_ gauging stations together** (all; e.g., mHM-UFZ, GEM-Hydro). The latter leads to one final model setup (one parameter set) while the individual calibrations lead to _N_ model setups (_N_ parameter sets) and are hence more difficult to be transferred to other domains. 

| Model | Lead | Calibr. <br> Stations |Obj. 1 <br> Phase 0 | Obj. 1 <br> Phase 1 | Obj. 2 <br> Phase 0 | Obj. 2 <br> Phase 1 |
| :------------ | :--------------- | :--------------- | ------: | ------: | ------: | ------: |
| [ML-LSTM](https://github.com/julemai/GRIP-E/wiki/Machine-Learning-models#ml-lstm) | Gauch & Lin | all |  n/a | 0.79 | n/a | 0.79 |
| [ML-XGBoost](https://github.com/julemai/GRIP-E/wiki/Machine-Learning-models#ml-xgboost) | Gauch & Lin | all |  n/a | 0.36 | n/a | 0.26 |
| [LBRM](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#large-basin-runoff-model--lbrm) | Fry & Bradley    | single | 0.41    | 0.66    | 0.57    | 0.72    |
| [GR4J-Raven-lp](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#raven-modeling-framework) | Shen & Tolson       | single | 0.08    | 0.63    | 0.07    | 0.67    |
| [GR4J-Raven-sd](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#raven-modeling-framework) | Shen & Tolson    | single | 0.07    | 0.64    | 0.06    | 0.67    |
| [HYMOD2-DS](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#hydrological-model--hymod2-ds) | Roy & Wi | single | -1.52   | 0.74    | -0.19   | 0.73 |
| [SWAT-EPA](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#soil--water-assessment-tool---swat-model)          | Ni & Yuan        | single | -0.17   | 0.19    | -0.22   | n/a |
| [SWAT-Guelph](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#soil--water-assessment-tool---swat-model)          | Shrestha & Daggupati       | single | -0.19   | 0.55    | -0.39   | 0.59 |
| [mHM-Waterloo](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#mhm-Waterloo)| McLeod, Basu & Kumar      | single | 0.35   | 0.76    | 0.37    | 0.78 |
| [mHM-UFZ](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#mhm-UFZ)          | Rakovec, Samaniego & Attinger | all | 0.24   | 0.66    | 0.27    | 0.67 |
| [HYPE](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#hydrological-predictions-for-the-environment--hype-model)          | Awoye & Stadnyk | all   | 0.08  | 0.52    | 0.08  | 0.48    |
| [VIC](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#variable-infiltration-capacity---vic-model)           | Shen & Tolson | all     | 0.22    | 0.41    | 0.37    | 0.43    |
| [VIC-GRU](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#variable-infiltration-capacity---vic-model)       | Gharari | all           | 0.21    | 0.42    | 0.32    | 0.43    |
| [GEM-Hydro](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#global-environmental-multi-scale-hydrology---gem-hydro-model) | Gaborit | all  | 0.38    | 0.51    | 0.36    | 0.44    |
| [MESH-SVS](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#modélisation-environnementale-communautaire---surface-hydrology--mesh-model) | Gaborit & Princz | all        | 0.33    | 0.48    | 0.33    | 0.46    |
| [MESH-CLASS](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#modélisation-environnementale-communautaire---surface-hydrology--mesh-model) | Haghn., Elshamy & Princz | all        | -0.05   | 0.34    | 0.16    | 0.40    |
| [WATFLOOD](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#watflood-model)      | Seglenieks & Temgoua      | all | -1.09   | 0.33    | -0.50   | 0.32    |

### Results for both objectives and calibration/validation


<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/figure_2.png" width="90%" height="90%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 1</b>: The performance of the participating models in calibration and validation (A,B and C,D respectively) for each gauging station of objective 1 and 2. The colored tiles indicated the Nash-Sutcliffe efficiency (NSE) per gauge and model while the median NSE over all gauging stations is displayed to the right. The black horizontal lines separate i) Machine Learning models from ii) models that are calibrated at each individual streamflow gauge from iii) models that are calibrated over the entire domain calibrating all streamflow gauges simultaneously. The hatched tiles (validation only) mark gauging stations that have informed the calibration of the corresponding models.
    </figcaption>
    </font>
</figure>

