## How to run

Before running first-level analyses, you need to have set up three files:
1. [cat file](#cat-files)
2. [para file](#para-files)
3. [build-contrasts file](#build-contrasts-file)

To run first-level analyses, use the high-level script **firstlevel_PL2017.m** in /mindhive/evlab/u/Shared/ANALYSIS

Command: firstlevel_PL2017(subject,experiment)  
Example: firstlevel_PL2017('408_FED_20160617a_3T2_PL2017', 'langlocSN')

Output: firstlevel_<<experiment>experiment> folder

**firstlevel_PL2017.m** automatically generates the [model config file](#model-config-file) used in first-level analyses, then executes the [evlab_run_model.m](#evlab_run_model), script using the steps defined in the standard [first-level config file](#first-level-config-file).

Optional 3rd argument: 'npmod' (to model each unique instance of a condition with [non-parametric modulation](#non-parametric-modulation).

## Cat files
Cat files lives in the subject folder. They indicate in which functional scans an experiment was run, and point to the [para files](para-files) associated with those runs. 

Cat files are named <<subject>subject>_<<expt>expt>.cat

Cat files include three fields:

#runs: the indices of the functional runs in which the experiment was administered. For instance, if the functional run numbers given in the preprocessing stream are 5, 7, and 9, and you want only runs 7 and 9 to be analyzed for this experiment, then the numbers given here should be 2 and 3. HINT: get the functional run indices for an experiment from **run_summary.txt**.
 
#path: the path to where the para files live in mindhive.

#files: the names of the para files

An example cat file is available for download [here](https://www.dropbox.com/sh/rsv3p509fsixn3w/AADzKOerqCHf3_lkxI6wjigYa?dl=1)

## Para files

## Build-contrasts file

## Experiment config file

## First-level config file

## Non-parametric modulation

## evlab_run_model