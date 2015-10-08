# Software Details for the VIC/iRODS Data Pre-Processing Pipeline

##### Bakinam T. Essawy*
##### Jonathon L. Goodall*
###### *Department of Civil and Environmental Engineering, University of Virginia, Charlottesville, Virginia 


## precipitation.r

### processncdcPrcp.r

Description: Process precipitation data from study area.

Shell scripts used: run_convert_prcp.scr
Argument file: None 

Source code: convertPrcp.cpp 
Source code language: C++
Compiler used: g++ 
Operating system: Ubuntu
Input files: prcpncdc.inf, one or more weather station files 
Output files: prcp.daily, prcp.inf

### readPreprocDly.r

Description: Formatting the combined data


Shell scripts used: inputPrcp.scr
Argument files:  prcp.daily, prcp.inf, and basin_prcp.fmt

Source code: read_prec_dly.f
Source code language: FORTRAN
Compiler used: f77 –o 
Additional information from the FORTRAN code:
This program reads the output from the script previous script and formats the daily precipitation so the regrid program can read them. It uses the daily data and the station information files
Output file: prcpncdc.daily

### precTobAdj.r

Description: Time of adjustment of the combined data


Shell scripts used: prcp_tobAdj.scr
Argument files: prec_tob_adj.input

Source code: prec_tob_adj.f
Source code language: FORTRAN
Compiler used: f77 –o 
Additional information from the FORTRAN code:
This program reads the output from the read_prec_dly.f program and adjusts the daily precipitation to account for the time of observation for each gauge. This prepares a new file in the same format as the .fmt file for input to the regridding program.
Input files: basin_prcp.fmt, prcp.inf, and coop_tob.his
Output file: basin_prcp_adj.fmt

### createMask.r

Description: Create mask (ascii file) for the study area

Shell scripts used: run_convert_tif_ascii.scr
Argument file: None 

Source code: convert_tif_ascii.py, tiff2ascii.py
Source code language: Python
Libraries used: sys, Image, logging, gdal
Input files: DEM.tif,  
Output files: mask_125.asc

### regridPrcp.r

Description: Regridding the precipitation data for the basin
This script will store the content of the regridPrcp directory to the tmp directory under the name of prcp.log

Shell scripts used: regrd_prcp.scr
Argument file: None 
Input files: regrdPrcp  
Output files: prcp.log, adjprcp_grid.grd


### mkMonthlyPrcp.r

Description: Estimate monthly precipitation from NCDC data


Shell scripts used: mk_monthly_ir.scr
Argument files: None

Source code: mk_monthly.c
Source code language: C
Compiler used: gcc –o  
Additional information from the C code:
This program reads the output file from the regridding program (adjprcp_grid.grd). It then generates monthly values for jan,feb,mar,etc that will be used together with PRISM data to scale the timeseries in each gridcell     
Input files: adjprcp_grid.grd
Output file: mk_monthly/*.monthly

Shell scripts used: run.mk_monthly.scr
Argument files: None
 
Additional information from the additional script run.mk_monthly.scr:
This script is used to run 'mk_monthly'. The output directory for 'jan.monthly, feb.monthly, etc, must be made before program execution. binflag=1 means data is in 2-byte signed binary formatmult is the data multiplier (saved as data*mult) -- only used for binary    
Input files: 'mk_monthly/*
Output file: mk_mnth/monthly.*
