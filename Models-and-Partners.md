
The participating models are listed below. The partners responsible for setting up the models and performing the model runs are:

Model     | Partner         | Institution
:-------  | :-------------  | :-------- 
GEM-Hydro | <a href="mailto:etienne.gaborit@canada.ca">Etienne Gaborit</a> | ECCC
[HYPE](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#hydrological-predictions-for-the-environment--hype-model) | <a href="mailto:juliane.mai@uwaterloo.ca">Juliane Mai </a>    | UWaterloo 
LBRM      | <a href="mailto:lauren.m.fry@usace.army.mil">Lauren Fry</a>      | USACE     
[MESH](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#modélisation-environnementale-communautaire---surface-hydrology--mesh-model)      | ??              | ??       
[VIC](https://github.com/julemai/GRIP-E/wiki/Models-and-Partners#variable-infiltration-capacity---vic-model)  | <a href="mailto:hongren.shen@uwaterloo.ca">Hongren Shen</a>  <br> <a href="mailto:shervan.gharari@usask.ca">Shervan Gharari</a>  | UWaterloo <br> USask   
WRF-Hydro | <a href="mailto:drew.gronewold@noaa.gov">Drew Gronewold</a>  | NOAA      

The details on the models can be found in the following sections. At least the version and a download link of model source code should be given. The specification of example data to test the model can be given as well.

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
        <td align="left"><a href="mailto:y536liu@uwaterloo.ca">Joy Liu</a> for setting up Grand River <br> <a href="mailto:juliane.mai@uwaterloo.ca">Juliane Mai</a> for setting up Lake Erie</td>
    </tr>
</table>

Notes: 
* lumped model
* compiles and runs under Unix after minor revision of file units and line termination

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
        <td align="left"><a href="mailto:juliane.mai@uwaterloo.ca">???</a> for setting up Lake Erie <br> <a href="mailto:daniel.princz@usask.ca">Daniel Princz</a> for code questions</td>
    </tr>
</table>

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

Notes: 
* distributed inputs possible
* version has no routing
* compiles and runs under Unix


