This table is in progress. It this is a continuation of a small beginning in issue [#216](https://github.com/r4ss/r4ss/issues/216), further inspired by request for missing sections that aren't being read. Hopefully this table will help ensure that all elements of Report.sso get read by SS_output and perhaps also lead to more consistent naming conventions in r4ss (as noted in issue [#141](https://github.com/r4ss/r4ss/issues/216)).

Report.sso keyword           | Objects in list created by SS_output function in r4ss
--                           | --
DEFINITIONS                  | Split into separate variables: $nseasons, $seasfracs, $seasdurations, $FleetNames
LIKELIHOOD                   | $likelihoods_used, $likelihoods_by_fleet, and $Parm_devs_detail (not currently working)
Input_Variance_Adjustment    | NA
PARAMETERS                   | $parameters
DERIVED_QUANTITIES           | $derived_quants
MGparm_By_Year_after_adjustments | $MGparmAdj
selparm(Size)_By_Year_after_adjustments | $SelSizeAdj
selparm(Age)_By_Year_after_adjustments | $SelAgeAdj
RECRUITMENT_DIST             | $recruitment_dist (a list containing $recruit_dist, $recruit_dist_Bmark, and $recruit_dist_endyr
MORPH_INDEXING               | $morph_indexing
SIZEFREQ_TRANSLATION         | NA (only present for models using generalized size frequency data)
MOVEMENT                     | $movement
EXPLOITATION                 | $exploitation
TIME_SERIES                  | $timeseries
SPR_series                   | $sprseries
Kobe_Plot                    | $Kobe (also $Kobe_warn and $Kobe_MSY_basis for info from header of this table)
SPAWN_RECRUIT                | $recruit
INDEX_1                      | NA
INDEX_2                      | $cpue
INDEX_3                      | NA
CATCH                        | $catch
DISCARD_SPECIFICATION        | $discard_spec
DISCARD_OUTPUT               | $discard
DISCARD_MORT                 | NA
MEAN_BODY_WT                 | $mean_body_wt
MEAN_SIZE_TIMESERIES         | $growthseries
AGE_LENGTH_KEY               | $ALK
AGE_AGE_KEY                  | $AAK
FIT_LEN_COMPS                | $len_comp_fit_table
FIT_AGE_COMPS                | $age_comp_fit_table
FIT_SIZE_COMPS               | $size_comp_fit_table
OVERALL_COMPS                | NA
LEN_SELEX                    | $sizeselex (Factor=="Lsel")
RETENTION                    | $sizeselex (Factor=="Ret")
KEEPERS                      | $sizeselex (Factor=="Keep")
DEADFISH                     | $sizeselex (Factor=="Dead")
AGE_SELEX                    | $ageselex
ENVIRONMENTAL_DATA           | NA
TAG_Recapture                | $tagrelease
NUMBERS_AT_AGE               | $natage
BIOMASS_AT_AGE               | $batage
NUMBERS_AT_LENGTH            | $natlen
BIOMASS_AT_LENGTH            | $batlen
CATCH_AT_AGE                 | $catage
BIOLOGY                      | $biology
SPR/YPR_PROFILE              | $equil_yield
ACTUAL_SELECTIVITY_MSY       | NA
KNIFE_AGE_SELECTIVITY_MSY    | NA
SLOT_AGE_SELECTIVITY_MSY     | NA
Dynamic_Bzero (header for sections below)  | $Dynamic_Bzero 
Spawning_Biomass_Report_1    | included in $Dynamic_Bzero
NUMBERS_AT_AGE_Annual_1      | $natage_annual_1_no_fishery 
Z_AT_AGE_Annual_1            | $M_at_age
Spawning_Biomass_Report_2    | included in $Dynamic_Bzero
NUMBERS_AT_AGE_Annual_2      | $natage_annual_2_with_fishery 
Z_AT_AGE_Annual_2            | $Z_at_age
