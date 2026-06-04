## Overal Instructions

Similarly to structure of EPA Emission Modeling Platform (EMP), in this SMOKE Example Case this directory contains run scripts 
for onroad onroad mobile source emissions. These are emissions created by vehicles that drive on roads. Unlike other sectors which start from estimates of emissions, this processing starts with activity data, which gets combined with emission factors to calculate emissions.

First, source the directory definitions script:


```
> source <directory where Example Case data was downloaded to>/smoke_example_case_v3/2022he_cb6_22m/scripts/directory_definitions.csh
```

Switch to the onroad input directory to take a look at the activity data that gets used for the onroad mobile sources.

```
> cd $CASEINPUTS/onroad/
```

```
> ls
```

```
HOTELING_2022v2_monthly_21may2025_v4.csv
ONI_2022v2_full_monthly_21may2025_v1.csv
STARTS_2022v2_CONUS_monthly_27may2025_nf_v1.csv
VMT_2022v2_full_monthly_11apr2025_v3.csv
VPOP_2022v2_full_21may2025_v1.csv
eftables
```


The `eftables` directory contains the emission factors created by MOVES. For this example case, we're using emission factors for a single state (New York), with seven representative counties within that state, and a single representative month (1 = winter).

```
> ls eftables
```

```
rateperdistance_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_1.csv
rateperdistance_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_7.csv
rateperdistance_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36029_1.csv
rateperdistance_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36029_7.csv
rateperdistance_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36103_1.csv
rateperdistance_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36103_7.csv
rateperhour_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_1.csv
rateperhour_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_7.csv
rateperhour_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36029_1.csv
rateperhour_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36029_7.csv
rateperhour_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36103_1.csv
rateperhour_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36103_7.csv
rateperhouroni_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_1.csv
rateperhouroni_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_7.csv
rateperhouroni_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36029_1.csv
rateperhouroni_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36029_7.csv
rateperhouroni_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36103_1.csv
rateperhouroni_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36103_7.csv
rateperprofile_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_01.csv
rateperprofile_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_07.csv
rateperprofile_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36029_01.csv
rateperprofile_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36029_07.csv
rateperprofile_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36103_01.csv
rateperprofile_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36103_07.csv
rateperstart_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_1.csv
rateperstart_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_7.csv
rateperstart_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36029_1.csv
rateperstart_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36029_7.csv
rateperstart_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36103_1.csv
rateperstart_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36103_7.csv
ratepervehicle_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_1.csv
ratepervehicle_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_7.csv
ratepervehicle_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36029_1.csv
ratepervehicle_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36029_7.csv
ratepervehicle_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36103_1.csv
ratepervehicle_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36103_7.csv
```

For a given county (e.g. 36007), each file contains emission factors for a different mode.

```
> ls eftables/*36007*
```

```
eftables/rateperdistance_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_1.csv
eftables/rateperdistance_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_7.csv
eftables/rateperhour_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_1.csv
eftables/rateperhour_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_7.csv
eftables/rateperhouroni_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_1.csv
eftables/rateperhouroni_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_7.csv
eftables/rateperprofile_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_01.csv
eftables/rateperprofile_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_07.csv
eftables/rateperstart_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_1.csv
eftables/rateperstart_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_7.csv
eftables/ratepervehicle_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_1.csv
eftables/ratepervehicle_smoke_aq_cb6_saprc_20250402_rates2022v2-2022-20250306_36007_7.csv
```

For instance, the rate-per-distance (RPD) factors estimate emissions produced while vehicles are driving on roads, such as running exhaust and brakewear. The RPD factors are given in grams-per-vehicle-mile and are combined with vehicle miles traveled (VMT) activity data.

The VMT activity data is stored in the activity inventory file named VMT_2022v2_full_monthly_11apr2025_v3.csv. This file lists VMT for each county, broken down by fuel type, vehicle type, and road type.

The other activity inventory files in the $CASEINPUTS/onroad/ directory contain the following types of activity data:

+ HOTELING_2022v2_monthly_21may2025_v4.csv
    - Extended idling by heavy-duty diesel truck (hotelling hours)
    - Used with rate-per-hour (RPH) emission factors
+ ONI_2022v2_full_monthly_21may2025_v1.csv
    - Off-network idling
    - Used with rate-per-hour-oni (RPHO) emission factors
+ STARTS_2022v2_CONUS_monthly_27may2025_nf_v1.csv
    - Number of vehicle starts
    - Used with rate-per-start (RPS) emission factors
+ VMT_2022v2_full_monthly_11apr2025_v3.csv
    - Vehicle miles traveled
    - Used with rate-per-distance (RPD) emission factors
+ VPOP_2022v2_full_21may2025_v1.csv
    - Vehicle population counts
    - Used with rate-per-profile (RPP) and rate-per-vehicle (RPV) emission factors

Next, lets look at the run scripts used for onroad mobile sources.

```
> cd $CASESCRIPTS/onroad
```

```
> ls
```

```
Monthly_onroad_RPD_daily_12US1_2022he_cb6_22m.csh
Monthly_onroad_RPHO_daily_12US1_2022he_cb6_22m.csh
Monthly_onroad_RPH_daily_12US1_2022he_cb6_22m.csh
Monthly_onroad_RPP_daily_12US1_2022he_cb6_22m.csh
Monthly_onroad_RPS_daily_12US1_2022he_cb6_22m.csh
Monthly_onroad_RPV_daily_12US1_2022he_cb6_22m.csh
Monthly_onroad_merge_diesel_daily_12US1_2022he_cb6_22m.csh
Monthly_onroad_merge_gas_daily_12US1_2022he_cb6_22m.csh
```

The run scripts named Monthly_onroad_RP* each process one of the emission factor modes. These scripts need to run the following SMOKE programs:

+ Smkinven: read the appropriate activity inventory data for the mode
+ Spcmat: calculate factors to convert pollutants from the emission factors into model species
+ Grdmat: allocate county activity data to grid cells
+ Temporal: calculate hourly activity data
+ Smkreport: create reports summarizing the input activity data
+ Movesmrg: combine activity data with MOVES emission factors to create gridded, speciated, hourly emissions
    - Movesmrg will also create reports giving county total emissions by day

The run script Monthly_onroad_merge_gas_daily_12US1_2022he_cb6_22m.csh and Monthly_onroad_merge_diesel_daily_12US1_2022he_cb6_22m.csh combines the results of the individual RP* scripts into one set of onroad emissions files by fuel type (gas vs. diesel)



## Example Case: Processing Rate-Per-Hour (RPH) *onroad* sector
Navigate to the onroad run scripts directory and run the RPH run script:

```
> cd $CASESCRIPTS/onroad/
```

```
./Monthly_onroad_RPH_daily_12US1_2022he_cb6_22m.csh
```

Like the previous sectors you've run, you'll see various messages displayed as the script runs. The following SMOKE programs will be run: Smkinven, Spcmat, Grdmat, Smkreport, Temporal, and Movesmrg.

The onroad sector uses the "all" temporal approach, meaning hourly emissions are calculated for every day of the modeling period.

Once the run script finishes, the log analyzer will print a summary indicating successful completion of the rate-per-hour processing:

```
Finished getting data
Classifying message types...
Total number of known messages: 444788
Total number of unknown messages: 0
Level 1 analysis...
Finished classifying message types
Testing for exit priority <=  1
All message priorities >  1
```

As with previous sectors, each SMOKE program creates a log file. These are located in the newly created `$IMD_ROOT/onroad/RPH/logs/` directory.

```
> ls $IMD_ROOT/onroad/RPH/logs/
```

```
grdmat_RPH_onroad_jan_2022he_cb6_22m_12LISTOS.log
helper_scripts_list_onroad_2022he_cb6_22m_12LISTOS_all.txt
movesmrg_RPH_onroad_jan_2022he_cb6_22m_20220101_12LISTOS_cmaq_cb6ae7.log
movesmrg_RPH_onroad_jan_2022he_cb6_22m_20220102_12LISTOS_cmaq_cb6ae7.log
...
movesmrg_RPH_onroad_jan_2022he_cb6_22m_20220130_12LISTOS_cmaq_cb6ae7.log
movesmrg_RPH_onroad_jan_2022he_cb6_22m_20220131_12LISTOS_cmaq_cb6ae7.log
smkinven_RPH_onroad_jan_2022he_cb6_22m.log
smkreport_RPH_onroad_jan_2022he_cb6_22m_inv.log
smkreport_RPH_onroad_jan_2022he_cb6_22m_invgrid.log
spcmat_RPH_onroad_jan_2022he_cb6_22m_cmaq_cb6ae7.log
temporal_RPH_onroad_jan_2022he_cb6_22m_20220101_12LISTOS.log
timelog_onroad_2022he_cb6_22m_12LISTOS_all.txt
```

You'll see 31 Movesmrg log files, one for each day in the modeling period.

The gridded, speciated, hourly emissions files created by Movesmrg are located in `$CASE_ROOT/premerged/onroad/RPH/`:

```
> ls $CASE_ROOT/premerged/onroad/RPH/
```

```
emis_mole_RPH_onroad_20220101_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
emis_mole_RPH_onroad_20220102_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
...
emis_mole_RPH_onroad_20220130_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
emis_mole_RPH_onroad_20220131_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
```