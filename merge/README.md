## Merging Sectors

The final step in emissions processing is to merge the results from the individual sectors to create files ready for the air quality model. In this exercise, you'll merge the results from the sectors that you've processed previously.

First, we'll look at the "sectorlist" file that the merging run script uses to determine which sectors to merge.

```
> source <directory where Example Case data was downloaded to>/smoke_example_case_v3/2022he_cb6_22m/scripts/directory_definitions.csh
```

```
> cat $CASESCRIPTS/sectorlist_2022he_cb6_22m_withbeis_withrwc
```

```
sector,sectorcase,sectbaseyr,mrgapproach,prevyrspinup,endzip,speciation,mergesector,projectroot
"beis4","2022he_cb6_22m","2022","all","actualMet","N","","Y","<smoke_example_case_v3>"
"airports","2022he_cb6_22m","2022","all","SectBaseYr","N","","Y","<smoke_example_case_v3>"
"livestock","2022he_cb6_22m","2022","all","SectBaseYr","Y","","N","<smoke_example_case_v3>"
"nonroad","2022he_cb6_22m","2022","mwdss_Y","SectBaseYr","N","","Y","<smoke_example_case_v3>"
"np_oilgas","2022he_cb6_22m","2022","aveday_N","SectBaseYr","N","","N","<smoke_example_case_v3>"
"np_solvents","2022he_cb6_22m","2022","aveday_N","SectBaseYr","Y","","Y","<smoke_example_case_v3>"
"onroad_gas","2022he_cb6_22m","2022","all","SectBaseYr","Y","","Y","<smoke_example_case_v3>"
"onroad_diesel","2022he_cb6_22m","2022","all","SectBaseYr","Y","","Y","<smoke_example_case_v3>"
"nonpt","2022he_cb6_22m","2022","week_Y","SectBaseYr","N","","Y","<smoke_example_case_v3>"
"ptegu","2022he_cb6_22m","2022","all","SectBaseYr","Y","","N","<smoke_example_case_v3>"
"ptfire-rx","2022he_cb6_22m","2022","all","SectBaseYr","Y","","N","<smoke_example_case_v3>"
"ptfire-wild","2022he_cb6_22m","2022","all","SectBaseYr","Y","","N","<smoke_example_case_v3>"
"pt_oilgas","2022he_cb6_22m","2022","mwdss_Y","SectBaseYr","N","","N","<smoke_example_case_v3>"
"ptnonipm","2022he_cb6_22m","2022","mwdss_Y","SectBaseYr","N","","N","<smoke_example_case_v3>"
"rwc","2022he_cb6_22m","2022","all","SectBaseYr","Y","","Y","<smoke_example_case_v3>"
```

NOTE: In the above *sectorlist* table, `<smoke_example_case_v3>` is the path to smoke_example_case_v3 (e.g., `<directory where Example Case data was downloaded to>/smoke_example_case_v3/`)

This file lists each of the sectors you've processed in the example case. The column "mrgapproach" indicates the temporal approach used for each sector, i.e. nonroad uses the mwdss approach including holidays (mwdss_Y) while np_solvents uses aveday without holidays (aveday_N). The "mergesector" column indicates if the sector should be merged. For the example case, the sectors to be merged are airports, beis4, nonpt, nonroad, np_solvents, onroad_gas, onroad_diesel and rwc. Make sure that you have completed processing emissions for these sectors before continue. The point source sectors pt_oilgas, ptegu, and ptnonipm use inline emission files that will be provided as-is to CMAQ.

The merging run script will read the sectorlist file and determine which input files to provide to the SMOKE program Mrggrid for each day of the modeling period. The mapping of representative days for each day of the modeling period (January 2022) is specified in the file `$RUNSCRIPTS/smk_dates/2022/smk_merge_dates_202201.txt`

```
> cat $INSTALL_DIR/smoke5.2/scripts/smk_dates/2022/smk_merge_dates_202201.txt
```

```
    Date, aveday_N, aveday_Y,  mwdss_N,  mwdss_Y,   week_N,   week_Y,      all
20220101, 20220104, 20220101, 20220108, 20220101, 20220108, 20220101, 20220101
20220102, 20220104, 20220102, 20220109, 20220102, 20220109, 20220102, 20220102
...
20220130, 20220104, 20220104, 20220109, 20220109, 20220109, 20220109, 20220130
20220131, 20220104, 20220104, 20220103, 20220103, 20220103, 20220103, 20220131
```

The mrgapproach column in the sectorlist file matches the columns in the smk_merge_dates file, which lets the run script match up the appropriate representative day for each actual day in the modeling period.

Refer to [sectorlist descriptions](https://github.com/CEMPD/SMOKE/wiki/A.-Overall-Instructions-on-Running-SMOKE-using-EPA's-Emissions-Modeling-Platforms#sectorlist) for more information.


Switch to the merge run script directory and run the sector merge script:

```
> cd $CASESCRIPTS/merge/
```

```
> ./Sector_merge_12US1_2022he_cb6_22m_withbeis_withrwc.csh
```

Mrggrid will be run for each of the days in January, combining the results from the specified sectors. Once the run script finishes, you'll see a summary from the log analyzer:

```
Finished getting data
Classifying message types...
Total number of known messages: 66
Total number of unknown messages: 0
Level 1 analysis...
Finished classifying message types
Testing for exit priority <=  1
All message priorities >  1
```

Log files for Mrggrid are located in $IMD_ROOT/mrggrid/logs/:

```
> cd $IMD_ROOT/mrggrid/logs/
```

```
> ls
```

```
mrggrid_all_2022he_cb6_22m_20220101_12LISTOS_cmaq_cb6ae7_withbeis_withrwc.log
mrggrid_all_2022he_cb6_22m_20220102_12LISTOS_cmaq_cb6ae7_withbeis_withrwc.log
...
mrggrid_all_2022he_cb6_22m_20220130_12LISTOS_cmaq_cb6ae7_withbeis_withrwc.log
mrggrid_all_2022he_cb6_22m_20220131_12LISTOS_cmaq_cb6ae7_withbeis_withrwc.log
```

The merged model-ready files are located in a new subdirectory inside the $CASE_ROOT/smoke_out/ directory:

```
> cd $CASE_ROOT/smoke_out/2022he_cb6_22m/12LISTOS/cmaq_cb6ae7/merged_withbeis_withrwc/
```

```
> ls
```

```
README_2022he_cb6_22m_12LISTOS_withbeis_withrwc_premerged_sectors.txt
emis_mole_all_20220101_12LISTOS_withbeis_withrwc_2022he_cb6_22m.ncf
emis_mole_all_20220102_12LISTOS_withbeis_withrwc_2022he_cb6_22m.ncf
...
emis_mole_all_20220130_12LISTOS_withbeis_withrwc_2022he_cb6_22m.ncf
emis_mole_all_20220131_12LISTOS_withbeis_withrwc_2022he_cb6_22m.ncf
```

The run script automatically includes "_withbeis_withrwc" when naming the files to indicate that both the BEIS4 and RWC sectors have been merged. Depending on how you plan to run the air quality model, you may want to keep these sectors separate. To do so, edit the sectorlist file, set mergesector to N for the desired sectors, and run the merge run script.

Along with the merged files, the run script automatically creates a README file with details of which sectors were merged. This metadata about the merged sectors helps verify that the final model-ready files contain exactly the expected emissions. The complete package of emissions inputs to the air quality model would include the gridded, speciated, hourly files in the merged_withbeis_withrwc directory along with the inline emissions files and stack group files from point source sectors.


