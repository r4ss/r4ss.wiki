# This is a place to brainstorm design ideas and requirements for table-making functions that can be added to r4ss.

## Existing code (as of 5/26/15) includes the following:

"r4ss tables.r"
https://github.com/r4ss/testing/blob/master/r4ss%20tables.r
Has a variety of functions for making tables for a single model. Some not fully generalized. 

"SStableComparisons" 
https://github.com/r4ss/r4ss/blob/master/R/SStableComparisons.R
Used in conjunction with SSsummarize, can be used to produce tables comparing values across models. Values are drawn from likelihood components (not fleet specific), parameters, and derived quantities.

"get_likelihoods.R"
Function by @kellijohnson (shared by email)
"Generate a table of derived quantities and likelihood components across model runs."
Designed to facilitate output for inclusion in LaTeX documents via xtable.


## Ideas for next steps and future changes