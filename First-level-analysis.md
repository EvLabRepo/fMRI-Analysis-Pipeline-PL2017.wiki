## How to run

Before running first-level analyses, you need to have set up three files:
1. [cat file](#cat-file)
2. [para file](#para-file)
3. [build-contrasts file[(#build-contrasts-file)

To run first-level analyses, use the high-level script **firstlevel_PL2017.m** in /mindhive/evlab/u/Shared/ANALYSIS

Command: firstlevel_PL2017(subject,experiment)  
Example: firstlevel_PL2017('408_FED_20160617a_3T2_PL2017', 'langlocSN')

Output: firstlevel_<<experiment>experiment> folder

**firstlevel_PL2017.m** automatically generates the [model config file](#model-config-file) used in first-level analyses, then executes the [evlab_run_model.m](#evlab_run_model), script using the steps defined in the standard [first-level config file](#first-level-config-file).

Optional 3rd argument: 'npmod' (to model each unique instance of a condition with [non-parametric modulation](#non-parametric-modulation).

## Cat file

## Para file

## Build-contrasts file

## Experiment config file

## First-level config file

## Non-parametric modulation

## evlab_run_model