## Overal Instructions

Similarly to structure of EPA Emission Modeling Platform (EMP), in this SMOKE Example Case this directory contains run scripts 
for point sectors including `ptnonipm`, `ptfire-wild`, `ptfire-rx`, `ptagfire`, `ptegu`, `pt_oilgas`, `cmv_c3_12`, `cmv_c1c2_12`, and `airports`. 
Refer to [Run Script Structure for point](https://github.com/CEMPD/SMOKE/wiki/A.-Overall-Instructions-on-Running-SMOKE-using-EPA's-Emissions-Modeling-Platforms#casescriptspoint) for more information



## Example Case: Processing Airports Point Sector

In this example, you'll process the airports point source sector. This sector consists of emissions from aircraft and ground support equipment used at the airport. Compared to the previous nonpoint sectors, the inventory data contains a latitude and longitude for each source, which is used to determine which grid cell the emissions should be allocated to.

The airports inventory doesn't contain stack parameters and the sources will not be treated as elevated.

First, source the directory definitions script:


```
> source <directory where Example Case data was downloaded to>/smoke_example_case_v3/2022he_cb6_22m/scripts/directory_definitions.csh
```

Now switch into the directory containing the point sector run scripts:

```
> cd $CASESCRIPTS/point
```

Run the ls command to see a list of scripts in this directory:

```
> ls *airports*
```

The above command should list the following:

```
Annual_airports_daily_12US1_2022he_cb6_22m.csh
Annual_airports_onetime_12US1_2022he_cb6_22m.csh
```

The onetime script always needs to be run first for any point sector, so go ahead and run the onetime script for airports:

```
> ./Annual_airports_onetime_12US1_2022he_cb6_22m.csh
```

The script will run the SMOKE programs Smkinven, Spcmat, Grdmat, and Smkreport. When Grdmat runs, it won't use spatial surrogates but instead assigns sources to grid cells based on the source's coordinates.

Similar to the nonpoint sectors, the log analyzer will check for any errors and signal a successful finish.

```
Finished getting data
Classifying message types...
Total number of known messages: 47
Total number of unknown messages: 0
Level 1 analysis...
Finished classifying message types
Testing for exit priority <=  1
All message priorities >  1
```

Next, run the daily script for airports:

```
> ./Annual_airports_daily_12US1_2022he_cb6_22m.csh
```

This script runs Temporal and Smkmerge. The airports sector uses "all" temporal handling so Smkmerge is run for every day from January 1, 2022 to January 31, 2022.

The outputs from the airports sector are located in the directory $CASE_ROOT/premerged/airports and are similar to previous nonpoint outputs since the emissions are not elevated.

```
> cd $CASE_ROOT/premerged/airports
```

```
> ls
```

```
emis_mole_airports_20220101_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
emis_mole_airports_20220102_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
...
emis_mole_airports_20220130_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
emis_mole_airports_20220131_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
```

These ground-level emissions will be merged with the other non-elevated emissions in a later merge step.


## Example Case: Processing ptnonipm Point Sector

Processing steps for ptnonipm are similar to other point sectors. Make sure you're in the point sector run scripts directory and then run the ptnonipm onetime script:

```
> source <directory where Example Case data was downloaded to>/smoke_example_case_v3/2022he_cb6_22m/scripts/directory_definitions.csh
```

```
> cd $CASESCRIPTS/point
```

```
> ./Annual_ptnonipm_onetime_12US1_2022he_cb6_22m.csh
```

The script will run the SMOKE programs Smkinven, Spcmat, Grdmat, Smkreport, and Elevpoint.

The SMOKE program Elevpoint is used to specify which point sources should be treated as elevated. This process is controlled by the PELVCONFIG configuration file. Scroll through the ptnonipm onetime script to find the setting for PELVCONFIG:

```
> more Annual_ptnonipm_onetime_12US1_2022he_cb6_22m.csh
```

```
setenv PELVCONFIG "${GE_DAT}/point/pelvconfig_elevate_everything_17apr2020_v0.txt"
```

The PELVCONFIG file is located in the $GE_DAT/point directory.

```
> cat $GE_DAT/point/pelvconfig_elevate_everything_17apr2020_v0.txt
```

```
#Copied from version 1 of dataset pelvconfig_seca_c3 on Fri Apr 17 13:13:04 EDT 2020
#EXPORT_DATE=Fri Apr 04 12:31:55 EDT 2025
#EXPORT_VERSION_NAME=Initial Version
#EXPORT_VERSION_NUMBER=0

SMK_SOURCE P

/SPECIFY ELEV/
HT => 0.
/END/
```

In the PELVCONFIG file, criteria for selecting elevated sources are listed inside the section between the lines /SPECIFY ELEV/ and /END/. In this case, any source with a stack height greater than or equal to zero (HT >= 0.) will be treated as elevated. This means that all sources are elevated and thus will be included in the stack groups file output by Elevpoint and the inline emissions files output by Smkmerge.

Since the ptnonipm onetime run script ran the Elevpoint program, this means that the stack groups output file for the ptnonipm sector has been created. This file is put into a subdirectory of the $CASE_ROOT/smoke_out directory. The smoke_out directory is used for final output files, ready to be used as inputs to CMAQ. The outputs you've seen from running other sectors have been put into sector-specific directories inside $CASE_ROOT/premerged. These "premerged" outputs still need to go through a final merge step to create outputs in smoke_out. However, the stack groups file created by Elevpoint doesn't need further processing.

For now, the only output in the ptnonipm smoke_out directory is the stack groups file that Elevpoint just created:

```
>  ls $CASE_ROOT/smoke_out/2022he_cb6_22m/12LISTOS/cmaq_cb6ae7/ptnonipm/
```

```
stack_groups_ptnonipm_12LISTOS_2022he_cb6_22m.ncf
```

The stack groups file is a list of elevated point sources (19,393 for the domain in this example case) with coordinates, stack parameters, and grid cell assignments for each source.

After running the onetime programs for the ptnonipm sector, let's run the daily programs. If you've switched directories, return to the point sector run scripts directory and then run the ptnonipm daily script:

```
> cd $CASESCRIPTS/point
```

```
> ./Annual_ptnonipm_daily_12US1_2022he_cb6_22m.csh
```

The ptnonipm daily script will run the SMOKE programs Temporal and Smkmerge. The ptnonipm sector uses the Monday-weekday-Saturday-Sunday (mwdss) temporal approach and with RUN_HOLIDAYS = Y, which is the same as the nonroad sector you ran previously. This means that Smkmerge was run for holidays (January 1 and 2), Monday, January 3, 2022, Tuesday the 4th, Saturday the 8th, and Sunday the 9th.

Unlike previous sectors, Smkmerge hasn't created any files in the premerged directory $CASE_ROOT/premerged/ptnonipm/. Instead, the emissions are output to inline emissions files in the smoke_out directory:

```
ls $CASE_ROOT/smoke_out/2022he_cb6_22m/12LISTOS/cmaq_cb6ae7/ptnonipm/
```

```
inln_mole_ptnonipm_20220101_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
inln_mole_ptnonipm_20220102_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
inln_mole_ptnonipm_20220103_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
inln_mole_ptnonipm_20220104_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
inln_mole_ptnonipm_20220108_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
inln_mole_ptnonipm_20220109_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
stack_groups_ptnonipm_12LISTOS_2022he_cb6_22m.ncf
```

In addition to the stack groups file created by Elevpoint, now the directory contains an inline emissions file (inln_mole_ptnonipm_*) for each of the four days that Smkmerge ran. These files contain hourly speciated emissions for each source listed in the stack groups file. When used as inputs to CMAQ, the air quality model can calculate plume rise based on the data in the stack groups file and appropriately allocate the hourly emissions to each model layer.

