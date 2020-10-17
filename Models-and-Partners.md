
The participating models are listed below. The partners responsible for setting up the models and performing the model runs are:

Model     | Partner         | Institution
:-------  | :-------------  | :-------- 
[ML-LSTM](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#machine-learning-models) | <a href="mailto:martin.gauch@uwaterloo.ca">Martin Gauch</a><br><a href="mailto:jimmylin@uwaterloo.ca">Jimmy Lin</a>| UWaterloo <br>UWaterloo
[ML-XGBoost](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#machine-learning-models) | <a href="mailto:martin.gauch@uwaterloo.ca">Martin Gauch</a><br><a href="mailto:jimmylin@uwaterloo.ca">Jimmy Lin</a>| UWaterloo <br>UWaterloo
[LBRM](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#large-basin-runoff-model--lbrm)      | <a href="mailto:lauren.m.fry@usace.army.mil">Lauren Fry</a><br><a href="mailto:Emily.A.Bradley@usace.army.mil">Emily Bradley</a> | NOAA & USACE <br>USACE
[GR4J-Raven-lp](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#raven-modeling-framework) | <a href="mailto:hongren.shen@uwaterloo.ca">Hongren Shen</a><br><a href="mailto:btolson@uwaterloo.ca">Bryan Tolson</a>| UWaterloo <br> UWaterloo
[GR4J-Raven-sd](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#raven-modeling-framework) | <a href="mailto:hongren.shen@uwaterloo.ca">Hongren Shen</a><br><a href="mailto:btolson@uwaterloo.ca">Bryan Tolson</a>| UWaterloo <br> UWaterloo
[HYMOD2-DS](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#hydrological-model--hymod2-ds) | <a href="mailto:roy@unl.edu">Tirthankar Roy</a><br><a href="mailto:sungwookwi@ecs.umass.edu">Sungwook Wi</a>| UNebraskaLincoln <br>UMass
[SWAT-EPA](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#soil--water-assessment-tool---swat-model) | <a href="mailto:ni.xiaojing@epa.gov">Xiaojing Ni</a><br><a href="mailto:Yuan.Yongping@epa.gov">Yuan Yongping</a>| U.S. EPA<br>U.S. EPA
[SWAT-Guelph](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#soil--water-assessment-tool---swat-model) | <a href="mailto:shresthn@uoguelph.ca">Narayan Shrestha</a><br><a href="mailto:pdaggupa@uoguelph.ca">Prasad Daggupati</a>| UGuelph<br>UGuelph
[mHM-Waterloo](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#mhm-Waterloo) | <a href="mailto:mmmcleod@uwaterloo.ca">Meghan McLeod</a><br><a href="mailto:nandita.basu@uwaterloo.ca">Nandita Basu</a><br><a href="mailto:rohini.kumar@ufz.de">Rohini Kumar</a>| UWaterloo<br> UWaterloo<br>UFZ Leipzig
[mHM-UFZ](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#mhm-UFZ) | <a href="mailto:oldrich.rakovec@ufz.de">Oldrich Rakovec</a><br><a href="mailto:luis.samaniego@ufz.de">Luis Samaniego</a><br><a href="mailto:sabine.attinger@ufz.de">Sabine Attinger</a>| UFZ Leipzig<br> UFZ Leipzig<br>UFZ Leipzig
[HYPE](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#hydrological-predictions-for-the-environment--hype-model) | <a href="mailto:tricia.stadnyk@ucalgary.ca">Tricia Stadnyk </a> <br> <a href="mailto:oyemonbade.awoye@ucalgary.ca">Hervé Awoye </a>    | UCalgary <br> UCalgary 
[VIC](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#variable-infiltration-capacity---vic-model)  | <a href="mailto:hongren.shen@uwaterloo.ca">Hongren Shen</a><br><a href="mailto:btolson@uwaterloo.ca">Bryan Tolson</a> | UWaterloo <br> UWaterloo
[VIC-GRU](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#variable-infiltration-capacity---vic-model)  | <a href="mailto:shervan.gharari@usask.ca">Shervan Gharari</a>  | USask  
[GEM-Hydro](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#global-environmental-multi-scale-hydrology---gem-hydro-model) | <a href="mailto:etienne.gaborit@canada.ca">Étienne Gaborit</a> | ECCC 
[MESH-SVS](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#modélisation-environnementale-communautaire---surface-hydrology--mesh-model)      | <a href="mailto:etienne.gaborit@canada.ca">Étienne Gaborit</a><br><a href="mailto:daniel.princz@canada.ca">Daniel Princz</a>            | ECCC<br> ECCC 
[MESH-CLASS](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#modélisation-environnementale-communautaire---surface-hydrology--mesh-model)      | <a href="mailto:amin.haghnegahdar@usask.ca">Amin Haghnegahdar</a><br><a href="mailto:mohamed.elshamy@usask.ca">Mohamed Elshamy</a><br><a href="mailto:daniel.princz@canada.ca">Daniel Princz</a> | USask<br> USask <br> ECCC     
[WATFLOOD](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#watflood-model) | <a href="mailto:frank.seglenieks@canada.ca">Frank Seglenieks</a> | ECCC


The details on the models can be found in the following sections. At least the version and a download link of model source code should be given. The specification of example data to test the model can be given as well.

## Global Environmental Multi-scale Hydrology - GEM-Hydro model

GEM-Hydro consists of taking the GEM model outputs to force the SPS system (surface prediction system), which calls different routines for each surface type such as inland water, sea water, glaciers, sea ice, and land.
For land, the SVS land-surface scheme (or ISBA, but it is meant to be deprecated eventually and for hydrology SVS is preferred anyway) is used. This will then force the Watroute routing scheme. Therefore, we need these 4 systems: GEM, SPS, SVS, and Watroute.

### a) Global Environmental Multi-scale model - GEM

<table align="left">
    <tr>
        <td align="left">Webpage </td>
        <td align="left"><a href="https://wiki.cmc.ec.gc.ca/wiki/GEM/5.0">Webpage link (CMC internal)</a></td>
    </tr>
    <tr>
        <td align="left">Version </td>
        <td align="left">5.0 (Date ??)</td>
    </tr>
    <tr>
        <td align="left">Source </td>
        <td align="left">Not public</td>
    </tr>
    <tr>
        <td align="left">Language </td>
        <td align="left">Fortran 90 (mostly)</td>
    </tr>
    <tr>
        <td align="left">Sample data </td>
        <td align="left">Not available</td>
    </tr>
    <tr>
        <td align="left">Forcings/ output </td>
        <td align="left">Binary files (*.fst) with gridded values per variable, level and time-step</td>
    </tr>
    <tr>
        <td align="left">Contact </td>
        <td align="left">See <a href="https://wiki.cmc.ec.gc.ca/wiki/GEM/5.0">Webpage (CMC internal)</a></td>
    </tr>
</table>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

### b) Surface Prediction System - SPS

<table align="left">
    <tr>
        <td align="left">Webpage </td>
        <td align="left"><a href="https://wiki.cmc.ec.gc.ca/wiki/SPS">Webpage link (CMC internal)</a></td>
    </tr>
    <tr>
        <td align="left">Version </td>
        <td align="left">5.8 (Date ??)</td>
    </tr>
    <tr>
        <td align="left">Source </td>
        <td align="left">Follow instruction on <a href="https://wiki.cmc.ec.gc.ca/wiki/Hydrology">webpage (CMC internal)</a></td>
    </tr>
    <tr>
        <td align="left">Language </td>
        <td align="left">Fortran 90 (mostly)</td>
    </tr>
    <tr>
        <td align="left">Sample data </td>
        <td align="left">Available on Pegasus</td>
    </tr>
    <tr>
        <td align="left">Forcings/ output </td>
        <td align="left">Binary files (*.fst) with gridded values per variable, level and time-step</td>
    </tr>
    <tr>
        <td align="left">Contact </td>
        <td align="left">See <a href="https://wiki.cmc.ec.gc.ca/wiki/SPS">Webpage (CMC internal)</a></td>
    </tr>
</table>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Notes: 
* example data on Pegasus are under:<br>
  `/users/dor/armn/ega/data2/sps/experiments/GRIPO_CAPA4/pilot_aggr5_done`<br>
  `/users/dor/armn/ega/data2/sps/experiments/Champlain`
* for source code follow instructions on hydrology wiki page to download, compile and use the SPS code, but refer to the SPS webpage and SVS source code <a href="https://wiki.cmc.ec.gc.ca/wiki/Hydrology#Additional_available_Land_Surface_Schemes_.28LSS.29">Webpage (CMC internal)</a> to use the latest versions of both

### c) Land-surface scheme - SVS
<table align="left">
    <tr>
        <td align="left">Webpage </td>
        <td align="left"><a href="https://wiki.cmc.ec.gc.ca/wiki/SPS">Webpage link (CMC internal)</a></td>
    </tr>
    <tr>
        <td align="left">Version </td>
        <td align="left">1.0 (Date ??)</td>
    </tr>
    <tr>
        <td align="left">Source </td>
        <td align="left"><a href="svn://mrbsvn/mesh/sps/branches/svs_GEM_v5.8.rc2/">SVN access</a></td>
    </tr>
    <tr>
        <td align="left">Language </td>
        <td align="left">Fortran 90</td>
    </tr>
    <tr>
        <td align="left">Sample data </td>
        <td align="left">Same as SPS; SPS and SVS run together</td>
    </tr>
    <tr>
        <td align="left">Forcings/ output </td>
        <td align="left">Binary files (*.fst) with gridded values per variable, level and time-step</td>
    </tr>
    <tr>
        <td align="left">Contact </td>
        <td align="left"><a href="mailto:maria.abrahamowicz@canada.ca">Maria Abrahamowicz</a></td>
    </tr>
</table>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Notes: 
* example data on Pegasus are under:<br>
  `/users/dor/armn/ega/data2/sps/experiments/GRIPO_CAPA4/pilot_aggr5_done`<br>
  `/users/dor/armn/ega/data2/sps/experiments/Champlain`
* see <a href="https://wiki.cmc.ec.gc.ca/wiki/Hydrology">hydrology wiki page (CMC internal)</a> to download and compile at the same time as SPS 

### d) Routing model - Watroute
<table align="left">
    <tr>
        <td align="left">Webpage </td>
        <td align="left"><a href="https://wiki.cmc.ec.gc.ca/wiki/Hydrology#Additional_available_Land_Surface_Schemes_.28LSS.29">Webpage link (CMC internal)</a></td>
    </tr>
    <tr>
        <td align="left">Version </td>
        <td align="left">No version number</td>
    </tr>
    <tr>
        <td align="left">Source </td>
        <td align="left"><a href="svn://mrbsvn/mesh/watroute/trunk/">SVN access</a></td>
    </tr>
    <tr>
        <td align="left">Language </td>
        <td align="left">Fortran 90</td>
    </tr>
    <tr>
        <td align="left">Sample data </td>
        <td align="left">Available on Pegasus</td>
    </tr>
    <tr>
        <td align="left">Forcings/ output </td>
        <td align="left">Binary files (*.fst) with gridded values per variable, level and time-step</td>
    </tr>
    <tr>
        <td align="left">Contact </td>
        <td align="left"><a href="mailto:dorothy.durnford@canada.ca">Dorothy Durnford</a><br><a href="mailto:etienne.gaborit@canada.ca">Étienne Garborit</a><br><a href="mailto:younglan.shin@canada.ca">Shin Young</a><br></td>
    </tr>
</table>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Notes: 
* working experiment setup to use SVS forcing files on Pegasus are under:<br>
  `/users/dor/armn/ega/data2/dataloc2/watr_exp/Champlain`
* see <a href="https://wiki.cmc.ec.gc.ca/wiki/Hydrology#Additional_available_Land_Surface_Schemes_.28LSS.29">hydrology wiki page (CMC internal)</a> to compile 

## HYdrological Predictions for the Environment – HYPE model

<table align="left">
    <tr>
        <td align="left">Webpage </td>
        <td align="left"><a href="https://www.smhi.se/en/research/research-departments/hydrology/hype-1.7994">Webpage link</a></td>
    </tr>
    <tr>
        <td align="left">Version </td>
        <td align="left">5.2.1 (Nov 30, 2017)</td>
    </tr>
    <tr>
        <td align="left">Source </td>
        <td align="left"><a href="https://sourceforge.net/projects/hype/files/">Source code link</a></td>
    </tr>
    <tr>
        <td align="left">Language </td>
        <td align="left">Fortran 90</td>
    </tr>
    <tr>
        <td align="left">Sample data </td>
        <td align="left">3 demo basins <br> <a href="https://sourceforge.net/projects/hype/files/release ̇hype ̇5 ̇2 ̇1/">Sample data link</a></td>
    </tr>
    <tr>
        <td align="left">Forcings/ output </td>
        <td align="left">ASCII files (*.txt) with lumped inputs for watershed</td>
    </tr>
    <tr>
        <td align="left">Contact </td>
        <td align="left"><a href="mailto:y536liu@uwaterloo.ca">Joy Liu</a> for setting up Grand River <br> <a href="mailto:Tricia.Stadnyk@umanitoba.ca">Tricia Stadnyk </a> for setting up Lake Erie (major support) <br> <a href="mailto:juliane.mai@uwaterloo.ca">Juliane Mai</a> for setting up Lake Erie (minor support) </td>
    </tr>
</table>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Notes: 
* lumped model
* compiles and runs under Unix after minor revision of file units and line termination

## Large Basin Runoff Model – LBRM

<table align="left">
    <tr>
        <td align="left">Webpage </td>
        <td align="left"><a href="https://www.glerl.noaa.gov/pubs/fulltext/2002/20020030.pdf">Webpage link</a></td>
    </tr>
    <tr>
        <td align="left">Version </td>
        <td align="left">No version number assigned. (Feb 08, 2016)</td>
    </tr>
    <tr>
        <td align="left">Source </td>
        <td align="left">Not public. Personal communication with <a href="mailto:tim.hunter@noaa.gov">Tim Hunter</a></td>
    </tr>
    <tr>
        <td align="left">Language </td>
        <td align="left">Fortran 2003 (small amount C++ code)</td>
    </tr>
    <tr>
        <td align="left">Sample data </td>
        <td align="left">Not public. Personal communication with <a href="mailto:tim.hunter@noaa.gov">Tim Hunter</a><br>Lake Erie sub basin #1 </td>
    </tr>
    <tr>
        <td align="left">Forcings/ output </td>
        <td align="left">ASCII files (*.txt) with lumped inputs for sub-basins</td>
    </tr>
    <tr>
        <td align="left">Contact </td>
        <td align="left"><a href="mailto:tim.hunter@noaa.gov">Tim Hunter</a> <br> <a href="mailto:drew.gronewold@noaa.gov">Drew Gronewold</a></td>
    </tr>
</table>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Notes: 
* contact <a href="mailto:tim.hunter@noaa.gov">Tim Hunter</a> to obtain code
* contact <a href="mailto:tim.hunter@noaa.gov">Tim Hunter</a> to obtain sample data and setup
* latest version has not yet been tested outside the larger modeling framework that it typically is operated within (GLSHFS - Great Lakes Hydrological Forecasting System, which integrates the LBRM runoff forecast into a forecast of Net Basin Supply)
* DLBRM is the distributed version of LBRM and is not used in any operational forecasting framework
* input is daily air temperature (max/min) and total precipitation depth. 
* output is daily watershed outflow and end-of-day moisture storage in five conceptual tanks.

## Modélisation Environnementale communautaire - Surface Hydrology – MESH model

<table align="left">
    <tr>
        <td align="left">Webpage </td>
        <td align="left"><a href="https://wiki.usask.ca/display/MESH/About+MESH">Webpage link</a></td>
    </tr>
    <tr>
        <td align="left">Version </td>
        <td align="left">1.4.1037 (Feb 17, 2017)</td>
    </tr>
    <tr>
        <td align="left">Source </td>
        <td align="left"><a href="https://wiki.usask.ca/display/MESH/Releases">Source code link</a></td>
    </tr>
    <tr>
        <td align="left">Language </td>
        <td align="left">Fortran 77 and Fortran 90</td>
    </tr>
    <tr>
        <td align="left">Sample data </td>
        <td align="left">1 demo basin <br> <a href="https://wiki.usask.ca/display/MESH/Getting+Started">Sample data link</a></td>
    </tr>
    <tr>
        <td align="left">Forcings/ output </td>
        <td align="left">ASCII files (*.r2c) with gridded inputs per variable</td>
    </tr>
    <tr>
        <td align="left">Contact </td>
        <td align="left"><a href="mailto:mohamed.elshamy@usask.ca">Mohamed Elshamy</a> for setting up Lake Erie (CLASS)<br> <a href="mailto:etienne.gaborit@canada.ca">Étienne Gaborit</a> for setting up Lake Erie (SVS)<br> <a href="mailto:daniel.princz@usask.ca">Daniel Princz</a> for code questions</td>
    </tr>
</table>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Notes: 
* needs equi-distant inputs
* compiles and runs under Unix
* access to MESH developer SVN with write permission available through Juliane Mai
* netCDF support under development by Juliane Mai
* serial and MPI version available
* setup for Great Lakes found [here](https://wiki.usask.ca/pages/viewpage.action?pageId=244318252)

## Variable Infiltration Capacity - VIC model

<table align="left">
    <tr>
        <td align="left">Webpage </td>
        <td align="left"><a href="http://www.hydro.washington.edu/Lettenmaier/Models/VIC/Overview/ModelOverview.shtml">Webpage link</a></td>
    </tr>
    <tr>
        <td align="left">Version </td>
        <td align="left">5.0.1 (Feb 1, 2017)</td>
    </tr>
    <tr>
        <td align="left">Source </td>
        <td align="left"><a href="https://github.com/UW-Hydro/VIC/releases">Source code link</a></td>
    </tr>
    <tr>
        <td align="left">Language </td>
        <td align="left">C</td>
    </tr>
    <tr>
        <td align="left">Sample data </td>
        <td align="left">Stehekin basin <br> Master #17 <a href="https://github.com/UW-Hydro/VIC ̇sample ̇data">Sample data link</a></td>
    </tr>
    <tr>
        <td align="left">Forcings/ output </td>
        <td align="left">ASCII files (*.txt) per grid cell or <br> Setup, inputs, and outputs as netCDF</td>
    </tr>
    <tr>
        <td align="left">Contact </td>
        <td align="left"><a href="mailto:hongren.shen@uwaterloo.ca">Hongren Shen</a> for setting up Lake Erie <br> <a href="mailto:shervan.gharari@usask.ca">Shervan Gharari</a> for setting up whole Canada <br> <a href="mailto:nijssen@uw.edu">Bart Nijssen</a> for code questions</td>
    </tr>
</table>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Notes: 
* distributed inputs possible
* version has no routing
* compiles and runs under Unix

## WATFLOOD model

<table align="left">
    <tr>
        <td align="left">Webpage </td>
        <td align="left"><a href="	
www.watflood.ca">Webpage link</a></td>
    </tr>
    <tr>
        <td align="left">Version </td>
        <td align="left">No Version. (Frank has to update) </td>
    </tr>
    <tr>
        <td align="left">Source </td>
        <td align="left">Not public. Personal communication with <a href="mailto:frank.seglenieks@canada.ca">Frank Seglenieks</a></td>
    </tr>
    <tr>
        <td align="left">Language </td>
        <td align="left">Fortran 90</td>
    </tr>
    <tr>
        <td align="left">Sample data </td>
        <td align="left"><a href="http://www.civil.uwaterloo.ca/watflood/downloads/gr10k.zip">Sample data link</a></td>
    </tr>
    <tr>
        <td align="left">Forcings/ output </td>
        <td align="left">ASCII files (*.r2c) with gridded inputs per variable</td>
    </tr>
    <tr>
        <td align="left">Contact </td>
        <td align="left"><a href="mailto:frank.seglenieks@canada.ca">Frank Seglenieks</a> for WATFLOOD GRIP-E <br> <a href="mailto:kouwen@uwaterloo.ca">Nick Kouwen</a> for general WATFLOOD questions</td>
    </tr>
</table>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Notes: 
* None.

## Weather Research and Forecasting Model Hydrological modeling system - WRF-Hydro model

<table align="left">
    <tr>
        <td align="left">Webpage </td>
        <td align="left"><a href="https://ral.ucar.edu/projects/wrf_hydro/overview">Webpage link</a></td>
    </tr>
    <tr>
        <td align="left">Version </td>
        <td align="left">5 (public release end of May 2018)</td>
    </tr>
    <tr>
        <td align="left">Source </td>
        <td align="left"><a href="https://ral.ucar.edu/projects/wrf_hydro/model-code">Source code link (after May 2018)</a></td>
    </tr>
    <tr>
        <td align="left">Language </td>
        <td align="left">Fortran</td>
    </tr>
    <tr>
        <td align="left">Sample data </td>
        <td align="left"><a href="https://ral.ucar.edu/projects/wrf_hydro/model-code">Sample data link</a> (will be made available with public release of version 5)</td>
    </tr>
    <tr>
        <td align="left">Forcings/ output </td>
        <td align="left">Input and output in CF-compliant NetCDF format</td>
    </tr>
    <tr>
        <td align="left">Contact </td>
        <td align="left"><a href="mailto:wrfhydro@ucar.edu">Support</a> for general technical support <br> <a href="mailto:lread@ucar.edu">Lauren Read</a> for setup of WRF-Hydro and code development<br> <a href="mailto:katelynw@ucar.edu">Katelyn Fitzgerald</a> for setup of WRF-Hydro and code development<br> <a href="mailto:drew.gronewold@noaa.gov">Drew Gronewold</a> for setup of WRF-Hydro</td>
    </tr>
</table>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Notes: 
* beta version of source code has been made available to beta users only (e.g., GLERL)
* public release of the version 5 code will occur by the end of May
* code will be available on the webpage linked above

## Soil & Water Assessment Tool - SWAT model 

<table align="left">
    <tr>
        <td align="left">Webpage </td>
        <td align="left"><a href="https://swat.tamu.edu">Webpage link</a></td>
    </tr>
    <tr>
        <td align="left">Version </td>
        <td align="left">ArcSWAT 2012.10.21</td>
    </tr>
    <tr>
        <td align="left">Source </td>
        <td align="left"><a href="https://swat.tamu.edu/software/arcswat/">Source code link</a></td>
    </tr>
    <tr>
        <td align="left">Language </td>
        <td align="left">Fortran</td>
    </tr>
    <tr>
        <td align="left">Sample data </td>
        <td align="left"><a href="https://swat.tamu.edu/workshops/instructional-videos/example/">Sample data link</a></td>
    </tr>
    <tr>
        <td align="left">Forcings/ output </td>
        <td align="left">Input and output in CF-compliant NetCDF format</td>
    </tr>
    <tr>
        <td align="left">Contact </td>
        <td align="left"><a href="mailto:ni.xiaojing@epa.gov">Xiaojing Ni</a> for general technical support <br> 
                         <a href="mailto:ni.xiaojing@epa.gov">Xiaojing Ni</a> for setup of SWAT</td>
    </tr>
</table>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Notes: 
* SWAT has original source code as Fortran, but users set up and run with GUI or executable as more convenient options.
* Semi-distributed (lumped) model



## RAVEN modeling framework

<table align="left">
    <tr>
        <td align="left">Webpage </td>
        <td align="left"><a href="http://raven.uwaterloo.ca">Webpage link</a></td>
    </tr>
    <tr>
        <td align="left">Version </td>
        <td align="left">???</td>
    </tr>
    <tr>
        <td align="left">Source </td>
        <td align="left"><a href="http://raven.uwaterloo.ca/files/v2.9/RavenSource2.9.zip">Source code link (v 2.9)<br>Revision used upon request of SVN registration</a></td>
    </tr>
    <tr>
        <td align="left">Language </td>
        <td align="left">C++</td>
    </tr>
    <tr>
        <td align="left">Sample data </td>
        <td align="left"><a href="http://raven.uwaterloo.ca/files/RavenTutorialFiles.zip">Sample data link</a></td>
    </tr>
    <tr>
        <td align="left">Forcings/ output </td>
        <td align="left">Input and output in CF-compliant NetCDF format or ASCII</td>
    </tr>
    <tr>
        <td align="left">Contact </td>
        <td align="left"><a href="mailto:hongren.shen@uwaterloo.ca">Hongren Shen</a> for model setup <br> 
                         <a href="mailto:jrcraig@uwaterloo.ca">James Craig</a> for general technical support<br> 
                         <a href="mailto:juliane.mai@uwaterloo.ca">Juliane Mai</a> for NetCDF support</td>
    </tr>
</table>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Notes: 
* Actual code version used here is not released yet and can be requested from <a href="mailto:jrcraig@uwaterloo.ca">James Craig</a> or via registration for the RAVEN SVN.
* RAVEN is a modeling framework. It was setup in lumped (lp) and semi-distributed (sd) GR4J mode. Please contact <a href="mailto:hongren.shen@uwaterloo.ca">Hongren Shen</a> for details.

## Machine Learning Models

<table align="left">
    <tr>
        <td align="left">Webpage </td>
        <td align="left"><a href="https://github.com/julemai/GRIP-E/wiki/Machine-Learning-models">Webpage link</a></td>
    </tr>
    <tr>
        <td align="left">Version </td>
        <td align="left"></td>
    </tr>
    <tr>
        <td align="left">Source </td>
        <td align="left"></td>
    </tr>
    <tr>
        <td align="left">Language </td>
        <td align="left"></td>
    </tr>
    <tr>
        <td align="left">Sample data </td>
        <td align="left"></td>
    </tr>
    <tr>
        <td align="left">Forcings/ output </td>
        <td align="left"></td>
    </tr>
    <tr>
        <td align="left">Contact </td>
        <td align="left"><a href="mailto:martin.gauch@uwaterloo.ca">Martin Gauch</a> for model setup 
    </tr>
</table>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Notes: 
* None.

## Noah-MP

<table align="left">
    <tr>
        <td align="left">Webpage </td>
        <td align="left"><a href="https://ral.ucar.edu/solutions/products/noah-multiparameterization-land-surface-model-noah-mp-lsm">Webpage link (overview and code of 2D driver)<br></a><a href="http://www.jsg.utexas.edu/noah-mp">Webpage link (users' site)</a></td>
    </tr>
    <tr>
        <td align="left">Version </td>
        <td align="left">Noah-MP Version 1.6</td>
    </tr>
    <tr>
        <td align="left">Source </td>
        <td align="left"><a href="https://github.com/julemai/GRIP-E/wiki/data/noah-mp_version_1.6.zip" download="noah-mp_version_1.6.zip">Source code download</a></td>
    </tr>
    <tr>
        <td align="left">Language </td>
        <td align="left">Fortran90/95 (small amount C code)</td>
    </tr>
    <tr>
        <td align="left">Sample data </td>
        <td align="left"><a href="https://github.com/julemai/GRIP-E/wiki/data/noah-mp_sample_data.zip" download="noah-mp_sample_data.zip">Sample data download</a></td>
    </tr>
    <tr>
        <td align="left">Forcings/ output </td>
        <td align="left">Input and output in CF-compliant NetCDF format</td>
    </tr>
    <tr>
        <td align="left">Contact </td>
        <td align="left"><a href="mailto:mnajafi7@uwo.ca">Mohammad Reza Najafi</a> for general questions<br><a href="mailto:mrahimim@uwo.ca">Melika Rahimimovaghar </a> for model setup 
    </tr>
</table>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Notes: 
* None.

## mHM-Waterloo

<table align="left">
    <tr>
        <td align="left">Webpage </td>
        <td align="left"><a href="www.ufz.de/mhm">Webpage link</a></td>
    </tr>
    <tr>
        <td align="left">Version </td>
        <td align="left">Version 5.10</td>
    </tr>
    <tr>
        <td align="left">Source </td>
        <td align="left"><a href="https://git.ufz.de/mhm/mhm">Git access</a></td>
    </tr>
    <tr>
        <td align="left">Language </td>
        <td align="left">Fortran90 and beyond</td>
    </tr>
    <tr>
        <td align="left">Sample data </td>
        <td align="left"><a href="https://git.ufz.de/mhm/mhm/tree/develop/test_domain">Sample data on Git</a></td>
    </tr>
    <tr>
        <td align="left">Forcings/ output </td>
        <td align="left">Input in NetCDF format, Output in NetCDF or ASCII</td>
    </tr>
    <tr>
        <td align="left">Contact </td>
        <td align="left"><a href="mailto:mhm-developers@ufz.de">mHM developers</a> for general questions<br><a href="mailto:mmmcleod@edu.uwaterloo.ca">Meghan McLeod</a> for model setup 
    </tr>
</table>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Notes: 
* mHM operates on grid cells and is using a Muskingum routing.
* it uses additional geology/lithology dataset for baseflow generation 
(<a href="https://www.geo.uni-hamburg.de/en/geologie/forschung/geochemie/glim.html">GLIM</a>).

## mHM-UFZ

<table align="left">
    <tr>
        <td align="left">Webpage </td>
        <td align="left"><a href="www.ufz.de/mhm">Webpage link</a></td>
    </tr>
    <tr>
        <td align="left">Version </td>
        <td align="left">Version 5.10</td>
    </tr>
    <tr>
        <td align="left">Source </td>
        <td align="left"><a href="https://git.ufz.de/mhm/mhm">Git access</a></td>
    </tr>
    <tr>
        <td align="left">Language </td>
        <td align="left">Fortran90 and beyond</td>
    </tr>
    <tr>
        <td align="left">Sample data </td>
        <td align="left"><a href="https://git.ufz.de/mhm/mhm/tree/develop/test_domain">Sample data on Git</a></td>
    </tr>
    <tr>
        <td align="left">Forcings/ output </td>
        <td align="left">Input in NetCDF format, Output in NetCDF or ASCII</td>
    </tr>
    <tr>
        <td align="left">Contact </td>
        <td align="left"><a href="mailto:mhm-developers@ufz.de">mHM developers</a> for general questions<br><a href="mailto:oldrich.rakovec@ufz.de">Oldrich Rakovec</a> for model setup 
    </tr>
</table>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Notes: 
* mHM operates on grid cells and is using a Muskingum routing.
* it uses additional geology/lithology dataset for baseflow generation 
(<a href="https://www.geo.uni-hamburg.de/en/geologie/forschung/geochemie/glim.html">GLIM</a>).

## HYdrological MODel – HYMOD2-DS

<table align="left">
    <tr>
        <td align="left">Webpage </td>
        <td align="left"><a href="https://www.hydroshare.org/resource/4fa250f7954e4cda9021b6c722cce8d6/">Webpage link</a></td>
    </tr>
    <tr>
        <td align="left">Version </td>
        <td align="left">Version 2 (2017)</td>
    </tr>
    <tr>
        <td align="left">Source </td>
        <td align="left"><a href="https://www.hydroshare.org/resource/4fa250f7954e4cda9021b6c722cce8d6/">Source code link</a></td>
    </tr>
    <tr>
        <td align="left">Language </td>
        <td align="left">Matlab</td>
    </tr>
    <tr>
        <td align="left">Sample data </td>
        <td align="left">???</td>
    </tr>
    <tr>
        <td align="left">Forcings/ output </td>
        <td align="left">Distributed inputs used here. Model version available where lumped inputs are used. Forcing provided in ASCII format. Outputs are in Matlab (*.mat) format.</td>
    </tr>
    <tr>
        <td align="left">Contact </td>
        <td align="left"><a href="mailto:roy@unl.edu">Tirthankar Roy</a> for setup <br> 
                         <a href="mailto:roy@unl.edu">Tirthankar Roy</a> for general HYMOD questions <br>
                         <a href="mailto:sungwookwi@ecs.umass.edu">Sungwook Wi</a> for input data processing</td>
    </tr>
</table>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

Notes: 
* lumped model
* model calibrated at each individual gauge station 