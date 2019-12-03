This wiki page is a place to brainstorm ideas for future changes to the messages and warnings output by r4ss.
The initial text here is copied from discussion about [Issue #79](https://github.com/r4ss/r4ss/issues/79).

### warnings
warnings like the one in SSplotBiology for models with empirical weight-at-age saying that growth plots probably don't make sense should be included in the caption for those plots using something like

    if(wtatage_switch){
      caption <- paste(caption, wtatage_warning)
    }
We could also have those plots skipped but then it would be good to add something to the HTML (perhaps a empty plot with caption) noting why they aren't present. A generic warning at the top of the function was a lazy shortcut that I took.

### debugging notes
statements about which plots have been produced are useful for debugging functions that crash but if the function crashes, you don't get the HTML so while it might be worthwhile to write this to a file, there's probably no use in saving it in a format suited for HTML viewing.

Note that the function `SS_readdat()` has an input `echoall` to help with debugging, and the function `SSplotPars` has a `debug` for this purpose. Coming up with a standardized way to turn on debugging messages across the package might be useful.

### informative info
* useful output from things like the recruitment bias adjustment and Francis tuning functions are already available in the figure captions but could perhaps be written to a text file or some more easily accessible format as well.
* three options exist in ``R``: (1) ``message()``, (2) ``warning()``, and (3) ``stop()``. Obviously, (3) will stop everything and is only recommended for fatal errors. I would think that most of what we are talking about falls into (2), where users can set ``option(warn = -1)`` if they want to suppress all warnings that are not controlled by the ``verbose`` argument. The functions `suppressMessages()` and `suppressWarnings()` can be explored as well.
