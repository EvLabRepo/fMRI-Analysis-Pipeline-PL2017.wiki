Cat files lives in the subject folder. They indicate in which functional scans an experiment was run, and point to the [para files](para-files) associated with those runs. 

Cat files are named <<subject>subject>_<<expt>expt>.cat

Cat files include three fields:

#runs: the indices of the functional runs in which the experiment was administered. For instance, if the functional run numbers given in the preprocessing stream are 5, 7, and 9, and now you want only runs 7 and 9 to be analyzed for this experiment, then the numbers given here should be 2 and 3. HINT: get the functional run indices for a given experiment from **run_summary.txt**.
 
#path: the path in mindhive to where the para files live.

#files: the names of the para files

An example cat file is available for download [here](https://www.dropbox.com/sh/rsv3p509fsixn3w/AADzKOerqCHf3_lkxI6wjigYa?dl=1)