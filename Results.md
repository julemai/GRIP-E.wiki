The model inter-comparison for the participating models after phase 1 (post-calibration) are shown below. The models and gauges are sorted such that patterns in performance can be seen more easily. A hierarchical clustering algorithm for the sorting. 

For objective 1 stations ([definition](https://github.com/julemai/GRIP-E/wiki/Objectives#objective-1-modelling-every-location-of-lake-erie-watershed-naturalized-monitoring-points)), models such as VIC, VIC-GRU, SWAT, GEM-Hydro, MESH-SVS, and WATFLOOD have consistently problems to simulate 6 stations. The models that do individual calibrations for each station (RAVEN-GR4J and LBRM) do not suffer from this and have a median performance of NSE > 0.6. SWAT seems to have problems to model almost all US stations (gauge names starting with '04').

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/compare_models_phase_1_objective_1.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 1</b>: The performance of the participating models for each gauge station of objective 1 is shown as coloured tiles. The colour indicated the Nash-Sutcliffe efficiency (NSE) per gauge and model while the median NSE over all 28 gauge stations of objective 1 is displayed on the right. 
    </figcaption>
    </font>
</figure>
<br>
<br>
For objective 2 ([definition](https://github.com/julemai/GRIP-E/wiki/Objectives#objective-1-modelling-every-location-of-lake-erie-watershed-naturalized-monitoring-points)), the overall performance of almost all models is slightly better than for objective 1. The more complex, distributed models (VIC, VIC-GRU, WATFLOOD, MESH-SVS, GEM-Hydro) seem to consistently problems to model 5 stations. RAVEN-GR4J (lumped and semi-distributed) and LBRM are again calibrated at each gauge and have hence a better performance than the other models.

<figure>
    <p align="center">
    <img src="https://github.com/julemai/GRIP-E/wiki/images/compare_models_phase_1_objective_2.png" width="70%" height="70%" />
    </p>
    <font size="1">
    <figcaption width="50%"> <b>Figure 2</b>: The performance of the participating models for each gauge station of objective 2 is shown as coloured tiles. The colour indicated the Nash-Sutcliffe efficiency (NSE) per gauge and model while the median NSE over all 31 gauge stations of objective 2 is displayed on the right. 
    </figcaption>
    </font>
</figure>