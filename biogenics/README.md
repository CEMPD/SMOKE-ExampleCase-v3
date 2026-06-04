## Processing Biogenic Emissions

First, source the directory definitions script:


```
> source <directory where Example Case data was downloaded to>/smoke_example_case_v3/2022he_cb6_22m/scripts/directory_definitions.csh
```

Each EPA's modeling platform typically includes normalized emissions calculated by Normbeis4 for the continental United States at both 12- and 36-kilometer resolutions. This ExampleCase package also includes the normalized emission file from Normbeis4 for the 12LISTOS domain. This normalized emission is applicable for the whole year and thus don't need to be processed for the individual days in the episode. 

The normalized emissions file is located in the intermediate data directory for the beis4 sector:

```
> cd $IMD_ROOT/beis4
```

```
> ls
```

```
beis_norm_emis_12LISTOS_2022he_cb6_22m.ncf
```

Here you can use visualization tool such as VERDI to visualize the normalized emissions file.

Switch into the biogenics run scripts directory:

```
> cd $CASESCRIPTS/biogenics
```


Run the script for the beis4 sector:

```
> ./Annual_beis4_12US1_2022he_cb6_22m.csh
```

The model-ready biogenic emissions files are located in the beis4 pre-merged directory. Unlike other sectors, these files were created by Tmpbeis4 instead of Smkmerge. Tmpbeis4 creates both outputs for both mass- and mole-based units.

```
> cd $CASE_ROOT/premerged/beis4
```

```
> ls emis_mass*
```

```
emis_mass_beis4_20220101_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
emis_mass_beis4_20220102_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
...
emis_mass_beis4_20220131_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
```

```
> ls emis_mole*
```

```
emis_mole_beis4_20220101_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
emis_mole_beis4_20220102_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
...
emis_mole_beis4_20220131_12LISTOS_cmaq_cb6ae7_2022he_cb6_22m.ncf
```

OPTIONAL:

Since the normalized emission file from Normbeis4 is typically provided with the emission modeling platform, Normbeis4 is not usually run. This section provides instructions for running Normbeis4 to create normalized emission file for the 12LISTOS domain, followed by rerunning Tmpbeis4 to complete the biogenic emission processing.

First, edit the $CASESCRIPTS/run_settings.txt file to enable the Normbeis4 program

> gedit $CASESCRIPTS/run_settings.txt

The $CASESCRIPTS/run_settings.txt file currently disables Normbeis4 with the following setting line:

```
# Sector, Grid, Environment Variable Name, Part, Start Date, End Date, Value
beis4, 12LISTOS, normbeis4, ALL, 0, 0, N
```

To enable Normbeis4, either change the setting under the Value column from N to Y, or comment out the normbeis4 line so that the SMOKE helper scripts will apply the default behavior which enables all relevant programs if no setting is specified.

```
# Sector, Grid, Environment Variable Name, Part, Start Date, End Date, Value
#beis4, 12LISTOS, normbeis4, ALL, 0, 0, N
```

Save the edits by hitting Save then Close the gedit window.

Normbeis4 requires BEISFAC, BELD6 and BIOMASS input files which are specified in theAnnual_beis4_12US1_2022he_cb6_22m.csh runscript

```
setenv BEISFAC   "${GE_DAT}/beis/beld6_efac_with_ag_yn_20aug2025_v0"
setenv BELD6     "${GE_DAT}/beis/BELD6.12LISTOS.ncf"
setenv BIOMASS   "${GE_DAT}/beis/BIOMASS.12LISTOS.ncf"
```

Rerun the script for the beis4 sector:

```
> ./Annual_beis4_12US1_2022he_cb6_22m.csh
```