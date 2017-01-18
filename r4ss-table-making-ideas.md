# Page for brainstorming ideas for table-making functions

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

## New contributions from Melissa Monk
Code associated with new stock assessment template includes various functions for making tables
https://github.com/melmonk/StockAssessment_template/blob/master/Rcode/Exec_summary_figs_tables.R
there may be some benefit in integrating these functions into r4ss package so that folks using Word can make use of them without running the rest of the template-related code.

## Ideas for next steps and future changes
To be added.