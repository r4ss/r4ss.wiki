We can use this space to list changes to the Roxygen notes as discussed in [Issue #311](https://github.com/r4ss/r4ss/issues/311).

Code below provides a method to get a list of parameters, but the list is long.

```
Rdir <- 'c:/github/r4ss/R'

Rfiles <- dir(Rdir)
param.table <- data.frame(file=NULL, param=NULL, stringsAsFactors=FALSE)
# loop over all files
for(ifile in 1:length(Rfiles)){
  lines <- readLines(file.path(Rdir, Rfiles[ifile]))
  param.lines <- lines[grep("@param", lines)]
  # loop over all parameter lines within this file
  if(length(param.lines) > 0){
    for(iparam in 1:length(param.lines)){
      # split using all white space
      param.line <- strsplit(param.lines[iparam], "[[:blank:]]+")[[1]]
      # select parameter name as first value after @param
      param.name <- param.line[which(param.line == "@param")+1]
      print(c(Rfiles[ifile], param.name))
      # add to table
      param.table <- rbind(param.table,
                           data.frame(file = Rfiles[ifile],
                                      param = param.name,
                                      stringsAsFactors=FALSE))
    }
  }
}

nrow(param.table)
## [1] 1496
length(unique(param.table$param))
## [1] 607

# make table of counts of each parameter
param.count.table <- as.data.frame(table(param.table$param))
param.count.table <- param.count.table[param.count.table$Freq > 1,]
nrow(param.count.table)
## [1] 199

# sort table
param.count.table <- param.count.table[order(param.count.table$Freq,
                                             decreasing = TRUE),]
# print table
print(head(param.count.table, 20), row.names = FALSE)
 ##       Var1 Freq
 ##    verbose   54
 ##    replist   31
 ##    plotdir   30
 ##    pheight   29
 ##     pwidth   29
 ##   cex.main   28
 ##      print   28
 ##     ptsize   28
 ##     punits   28
 ##       plot   27
 ##        res   27
 ##     labels   19
 ##       file   16
 ##        add   15
 ## fleetnames   14
 ##   subplots   14
 ##        dir   13
 ##        lwd   13
 ##  legendloc   12
 ##     fleets   10

# get subset of parameters with frequency greater than or equal to 15
top.params <- param.count.table$Var1[param.count.table$Freq >= 15]

# subset big table for just the top parameters
param.table2 <- param.table[param.table$param %in% top.params,]
print(head(param.table2[order(param.table2$param),], 20), row.names = FALSE)
 ##                     file    param
 ##                bubble3.R      add
 ##                 plotCI.R      add
 ##          SSplotBiology.R      add
 ##            SSplotCatch.R      add
 ##      SSplotCohortCatch.R      add
 ##      SSplotComparisons.R      add
 ##          SSplotIndices.R      add
 ##  SSplotMCMC_ExtraSelex.R      add
 ##          SSplotNumbers.R      add
 ##          SSplotRecdevs.R      add
 ##            SSplotSelex.R      add
 ##     SSplotSpawnrecruit.R      add
 ##              SSplotSPR.R      add
 ##       SSplotTimeseries.R      add
 ##            SSplotYield.R      add
 ##                bubble3.R cex.main
 ##          make_multifig.R cex.main
 ## make_multifig_sexratio.R cex.main
 ##              PinerPlot.R cex.main
 ##         SS_fitbiasramp.R cex.main
```