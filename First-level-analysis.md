## High-level script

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
Optional 4th argument (if using npmod): a single integer indicating the number of instances of each condition per run.

## Cat files
Cat files lives in the subject folder. They indicate in which functional scans an experiment was run, and point to the [para files](para-files) associated with those runs. 

Cat files are named <<subject>subject>_<<expt>expt>.cat

Cat files include three fields:

#runs   
The indices of the functional runs in which the experiment was administered. For instance, if the functional run numbers given in the preprocessing stream are 5, 7, and 9, and you want only runs 7 and 9 to be analyzed for this experiment, then the numbers given here should be 2 and 3. HINT: get the functional run indices for an experiment from **run_summary.txt**.
 
#path  
the path to where the para files live in mindhive.
(don't forget to add the specific experiment folder within the PARAS folder if your paras live there!)

#files  
the names of the para files

An example cat file is available for download [here](https://www.dropbox.com/sh/rsv3p509fsixn3w/AADzKOerqCHf3_lkxI6wjigYa?dl=1)

## Para files
Para files define which experimental conditions were shown during which TRs in a scan. A standard para file include three fields:

#onsets  
This field includes two columns (separated by whitespace). The first column indicates time *in TRs*. The second column indicates the index of which condition was shown (index in reference to the #names field). 

#names  
This field includes the named of each condition in an experiment. The order of conditions in this field corresponds to the condition indices used in the #onsets field. 

#durations   
This field includes the durations of each condition (*in TRs*) listed in the same order as they appear in the #names field. 

(OPTIONAL) #npmod  
List '1' for each condition to be modeled with [non-parametric modulation](#non-parametric-modulation).

e.g. the following (mini) para file for a functional scan where TR=2s, the 'Sentences' condition is shown for a duration of 10s at time 0 and time 30s, and the 'Pictures' conditions is shown for a duration of 10s at time 10s and time 20s.

#onsets  
0 1  
5 2  
10 2  
15 1 

#names   
Sentences Pictures 

#Durations  
5 5

## Build-contrasts file
The contrasts for all experiments analyzed in PL2017 live in a single text file called **contrasts_by_expt.txt** (in /mindhive/evlab/u/Shared/ANALYSIS). This file needs to be updated just once per experiment. The [high-level script](#high-level-script) uses **contrasts_by_expt.txt** to copy contrast names and definitions into the [model config file](#model-config-file).

To add a new experiment to **contrasts_by_expt.txt**, add the contrast names and definitions between the labels <<expt>expt> and <<expt>expt>_end. For instance:

langlocSN   
S S 1   
N N 1   
S-N S 1 N -1    
N-S N 1 S -1    
minusS S -1    
minusN N -1    
langlocSN_end 

## Model config file
The modelfiles*.cfg file lives in the subject folder. It is named modelfiles_<<expt>expt>.cfg. The [high-level script](#high-level-script) should automatically create this file. 

An modelfiles*.cfg file can be downloaded [here](https://www.dropbox.com/sh/cuekng3risvv36q/AADDQOKKp3jP1aYcrXle7guna?dl=1).

The modelfiles*.cfg file contains four fields:

#dataset: path to the .mat (evlab17_YEAR_MM_DD_<<RANDSTRING>RANDSTRING>.mat) preprocessing output in the nii folder.   
#design: path to the cat file.   
#model_name: experiment name.    
#contrasts: contrast names and definitions (pulled from [build-contrasts file](#build-contrasts-file).

## First-level config file
The standard **pipeline_model_Default.cfg** config file defined first-level analysis parameters. 

Non-standard config files are located in /software/evlab17. To view descriptions of _all_ analysis parameters options found in these config files, cd to /software/evlab17 in matlab and run "help evlab17_run_model".

## Non-parametric modulation
Non-parametric modulation (npmod) lets you model each instance of a condition individually. To run first-level analyses with npmod, you need to do two things:

i) Add a 4th #npmod field to the relevant [para files](#para-files) with a list of '1's for each condition to be modeled individually, in the same order as conditions appear in the #names field.

ii) Add the optional 3rd and 4th arguments when running [firstlevel_PL2017](#high-level-script). For example, if you are modeling the language localizer in which there are 8 trials of both sentences and non-wordlists per run, you would execute:

firstlevel_PL2017('subject', 'langlocSN', 'npmod', 8)

## evlab_run_model
evlab_run_model.m (in /software/evlab17) initiates first-level analysis and is executed by the high-level [firstlevel_PL2017.m](#high-level-script) script. If you need to run first-level without this script, the function takes two arguments:

evlab_run_model('full/path/to/subject/[modelfiles*.cfg](#model-config-file), '[first-level config file](#first-level-config-file)')
