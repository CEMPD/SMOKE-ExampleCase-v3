## Overal Instructions
Similarly to structure of EPA Emission Modeling Platform (EMP), in this SMOKE Example Case this directory contains run scripts 
for nonpoint sectors including `afdust`, `rail`, `np_oilgas`, `np_solvents`, `rwc`, `nonpt`, `livestock`, `fertilizer`, `nonroad`. 
Refer to [Run Script Structure for nonpoint](https://github.com/CEMPD/SMOKE/wiki/A.-Overall-Instructions-on-Running-SMOKE-using-EPA's-Emissions-Modeling-Platforms#casescriptsnonpoint) for more information



## Example Case: Processing a Nonpoint Sector (Residential Wood Combustion)

In this example, you'll run SMOKE for the nonpoint sector "rwc". This sector consists of residential wood combustion emissions, which are emissions from home wood burning devices like fireplaces, wood stoves, and outdoor fire pits.

To get started, source the directory definitions script:

```
source <directory where Example Case data was downloaded to>/smoke_example_case_v3/2022he_cb6_22m/scripts/directory_definitions.csh
```

Now switch into the directory containing the nonpoint sector run scripts:

```
cd $CASESCRIPTS/nonpoint
```

Run the ls command to see a list of scripts in this directory:

```
ls
```

The above command should list the following:

```
Annual_afdust_12US1_2022he_cb6_22m.csh
Annual_afdust_adj_12US1_2022he_cb6_22m.csh
Annual_nonpt_12US1_2022he_cb6_22m.csh
Annual_np_oilgas_12US1_2022he_cb6_22m.csh
Annual_np_solvents_12US1_2022he_cb6_22m.csh
Annual_openburn_12US1_2022he_cb6_22m.csh
Annual_rail_12US1_2022he_cb6_22m.csh
Annual_rwc_12US1_2022he_cb6_22m.csh
Monthly_fertilizer_12US1_2022he_cb6_22m.csh
Monthly_livestock_12US1_2022he_cb6_22m.csh
Monthly_nonroad_12US1_2022he_cb6_22m.csh
```

Each nonpoint sector has a separate run script. To run the RWC sector script:

```
././Annual_rwc_12US1_2022he_cb6_22m.csh
```

As the script runs, you'll see many messages scroll on the screen. Some of these messages are checks that the script is doing on the input files, like checking for duplicate records in cross-reference files. You'll also see the individual SMOKE programs being run. For the RWC sector, the following SMOKE programs need to be run:

`Smkinven`: imports the inventory containing residential wood combustion emissions
`Spcmat`: applies the speciation profiles to create the speciation matrix
`Grdmat`: applies spatial surrogates to create the gridding matrix
`Smkreport`: create various reports of the emissions at different stages of processing and detail levels
`Temporal`: applies temporal profiles to calculate hourly emissions
`Smkmerge`: merges the hourly emissions with the speciation matrix and gridding matrix to create model-ready outputs

For the RWC sector, the program Smkmerge is run for every day in the episode, i.e. each day in August. The script will take a few minutes to run.

After running all the SMOKE programs, the run script analyzes the log files produced by the SMOKE programs and checks for any problems. At the end of the messages printed by the script, you'll see a summary like so:

```
Finished getting data
Classifying message types...
Total number of known messages: 384
Total number of unknown messages: 0
Level 1 analysis...
Finished classifying message types
Testing for exit priority <=  1
All message priorities >  1
```

## Example Case: Processing a Nonroad Sector

Switch into the directory containing the nonpoint sector run scripts:

```
cd $CASESCRIPTS/nonpoint
```

After navigating to the nonpoint run scripts directory, run the script for the nonroad sector:

```
> ./Monthly_nonroad_12US1_2022he_cb6_22m.csh
```

Like the RWC sector, you'll see various messages displayed as the script runs. The same SMOKE programs need to be run: Smkinven, Spcmat, Grdmat, Smkreport, Temporal, and Smkmerge.

As the run script finishes, the log analyzer will print a summary indicating successful completion of the nonroad processing (Note that the example output shown below might be different from your run):

```
Finished getting data
Classifying message types...
Total number of known messages: 1307
Total number of unknown messages: 0
Level 1 analysis...
Finished classifying message types
Testing for exit priority <=  1
All message priorities >  1 
```

You'll now see a directory named "nonroad" inside $IMD_ROOT; this directory contains the intermediate files produced by the nonroad sector. To see which days Smkmerge was run for, check the log files in the $IMD_ROOT/nonroad/logs directory:

```
> cd $IMD_ROOT/nonroad/logs
```

```
> ls smkmerge*
```

```
smkmerge_nonroad_jan_2022he_cb6_22m_20220101_12LISTOS_cmaq_cb6ae7.log
smkmerge_nonroad_jan_2022he_cb6_22m_20220102_12LISTOS_cmaq_cb6ae7.log
smkmerge_nonroad_jan_2022he_cb6_22m_20220103_12LISTOS_cmaq_cb6ae7.log
smkmerge_nonroad_jan_2022he_cb6_22m_20220104_12LISTOS_cmaq_cb6ae7.log
smkmerge_nonroad_jan_2022he_cb6_22m_20220108_12LISTOS_cmaq_cb6ae7.log
smkmerge_nonroad_jan_2022he_cb6_22m_20220109_12LISTOS_cmaq_cb6ae7.log
```

You'll see the model-ready files corresponding to these days in the nonroad pre-merged directory:

```
> ls $CASE_ROOT/premerged/nonroad
```

```
emis_mole_nonroad_20220101_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
emis_mole_nonroad_20220102_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
emis_mole_nonroad_20220103_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
emis_mole_nonroad_20220104_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
emis_mole_nonroad_20220108_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
emis_mole_nonroad_20220109_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
```

To understand how these 6 days were selected as representative days in January 2022, examine content of `MRGDATE_FILES`

```
> cat ${INSTALL_DIR}/smoke5.2/scripts/smk_dates/2022/smk_merge_dates_202201.txt
```

```
    Date, aveday_N, aveday_Y,  mwdss_N,  mwdss_Y,   week_N,   week_Y,      all
20220101, 20220104, 20220101, 20220108, 20220101, 20220108, 20220101, 20220101
20220102, 20220104, 20220102, 20220109, 20220102, 20220109, 20220102, 20220102
20220103, 20220104, 20220104, 20220103, 20220103, 20220103, 20220103, 20220103
20220104, 20220104, 20220104, 20220104, 20220104, 20220104, 20220104, 20220104
20220105, 20220104, 20220104, 20220104, 20220104, 20220105, 20220105, 20220105
20220106, 20220104, 20220104, 20220104, 20220104, 20220106, 20220106, 20220106
20220107, 20220104, 20220104, 20220104, 20220104, 20220107, 20220107, 20220107
20220108, 20220104, 20220104, 20220108, 20220108, 20220108, 20220108, 20220108
20220109, 20220104, 20220104, 20220109, 20220109, 20220109, 20220109, 20220109
20220110, 20220104, 20220104, 20220103, 20220103, 20220103, 20220103, 20220110
20220111, 20220104, 20220104, 20220104, 20220104, 20220104, 20220104, 20220111
20220112, 20220104, 20220104, 20220104, 20220104, 20220105, 20220105, 20220112
20220113, 20220104, 20220104, 20220104, 20220104, 20220106, 20220106, 20220113
20220114, 20220104, 20220104, 20220104, 20220104, 20220107, 20220107, 20220114
20220115, 20220104, 20220104, 20220108, 20220108, 20220108, 20220108, 20220115
20220116, 20220104, 20220104, 20220109, 20220109, 20220109, 20220109, 20220116
20220117, 20220104, 20220104, 20220103, 20220103, 20220103, 20220103, 20220117
20220118, 20220104, 20220104, 20220104, 20220104, 20220104, 20220104, 20220118
20220119, 20220104, 20220104, 20220104, 20220104, 20220105, 20220105, 20220119
20220120, 20220104, 20220104, 20220104, 20220104, 20220106, 20220106, 20220120
20220121, 20220104, 20220104, 20220104, 20220104, 20220107, 20220107, 20220121
20220122, 20220104, 20220104, 20220108, 20220108, 20220108, 20220108, 20220122
20220123, 20220104, 20220104, 20220109, 20220109, 20220109, 20220109, 20220123
20220124, 20220104, 20220104, 20220103, 20220103, 20220103, 20220103, 20220124
20220125, 20220104, 20220104, 20220104, 20220104, 20220104, 20220104, 20220125
20220126, 20220104, 20220104, 20220104, 20220104, 20220105, 20220105, 20220126
20220127, 20220104, 20220104, 20220104, 20220104, 20220106, 20220106, 20220127
20220128, 20220104, 20220104, 20220104, 20220104, 20220107, 20220107, 20220128
20220129, 20220104, 20220104, 20220108, 20220108, 20220108, 20220108, 20220129
20220130, 20220104, 20220104, 20220109, 20220109, 20220109, 20220109, 20220130
20220131, 20220104, 20220104, 20220103, 20220103, 20220103, 20220103, 20220131
```

For each day in January 2022 (column 1), the other columns list the representative day to use for each temporal approach. The _N vs. _Y suffix indicates if holidays should be treated as separate days. January has two holidays (20220101 and 20220102) which are the differences between the corresponding _N and _Y columns.

Because nonroad were processed with L_TYPE = "mwdss",  M_TYPE = "mwdss", and RUN_HOLIDAYS = "Y", column mwdss_Y was applied to map 6 representative days to every calendar days in January: January 1 -2 for holidays; January 3 for representative Monday; January 4 for representative weekdays; and January 8 and 9 for representative Saturday and Sunday, respectively.

The $RUNSCRIPTS/smk_dates directory contains files that assign representative days for all the months in several years.

When the processing script is run, a sector-specific "procdates" file is created in the $IMD_ROOT/datefiles directory.

```
> cd $IMD_ROOT/datefiles
```

```
> ls procdates*
```

```
procdates_nonroad_jan_jan.txt
procdates_rwc_jan.txt
....
```

```
> cat procdates_nonroad_jan_jan.txt
```

```
20220101 000000 250000
20220102 000000 250000
20220103 000000 250000
20220104 000000 250000
20220108 000000 250000
20220109 000000 250000
```

In this same directory, you'll see the procdates file used for the RWC sector. This file lists all 31 days in the month since the RWC sector used the "all" temporal approach.

Later in the processing when the various sectors are merged together, the merge run script will understand which of these representative days to use for each individual day in January 2022.