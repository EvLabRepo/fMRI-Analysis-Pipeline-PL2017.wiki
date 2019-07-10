## High-level script

To run standard preprocessing, use the high-level script **preprocess_PL2017.m** in /mindhive/evlab/u/Shared/ANALYSIS

Command: preprocess_PL2017(subject)   
Example: preprocess_PL2017('408_FED_20160617a_3T2_PL2017')

Output: nii, motion and scripts folders inside subject folder

**preprocess_PL2017.m** creates the [run_summary.txt](#run-summary) file summarizing runs and experiments, identifies functional runs, creates the [data.cfg](#data-config-file) file used for preprocessing, then executes the [evlab_run_preproc.m](#evlab_run_preproc) script with the steps defined in the standard [prepocessing config file](#preprocessing-config-file).

Optional 2nd argument: functional runs, e.g. [5 7 9 11 13 15] (if you need to enter manually)

Optional 3rd argument: [prepocessing config file](#preprocessing-config-file) (to run non-standard types of preprocessing)

(once you run this it should take a while)

*If you are running into issues.  Try doing this in terminal:
nano .bashrc
export PATH="$PATH:~/scripts:/usr/lib/afni/bin:/mindhive/evlab/u/Shared/Useful_Scripts_EvLab_Perms"


## Run summary

The run_summary.txt file lives in each subject folder and shows which scans are functional runs, the number of TRs in each functional run, and which experiment(s) belong to each functional run. If more than one experiment could belong to a functional run (based on the number of TRs), the run summary lists all possible experiments.

If you run standard preprocessing using the [high-level script](#high-level-script), the run_summary.txt will be created automatically. Otherwise create one manually by running this command in terminal:
      
python /mindhive/evlab/u/Shared/Useful_Scripts/summarize_experiments_preproc.py -s <<subject>subject> -o run_summary.txt

If this is the first time this experiment is being run, you may have to edit summarize_experiments_preproc.py.  Add your experiment to the list along with the TRs for each run.  If there is another experiment with the same number of TRs as your experiment, simply add your experiment name after a slash. 

An example run_summary.txt file can be downloaded [here](https://www.dropbox.com/s/cl13psg3dzec5er/run_summary.txt?dl=1).

## Data config file

The data.cfg file lives in the subject folder. It points to the functional dicoms and lists the indices of functional runs. If you run preprocessing using the [high-level script](#high-level-script), the data.cfg file will be created automatically by pulling functional runs from run_summary.txt. Otherwise, you must create it manually.

An example data.cfg file can be downloaded [here](https://www.dropbox.com/s/gi23uzge0yc9q4b/data.cfg.rtf?dl=1).

The data.cfg file contains three fields:

#dicoms: path to each series of functional dicoms  
#functionals: indices of functional runs  
#RT: TR. Should be 2 (unless you use a TR other than 2s)

## Preprocessing config file
The standard **pipeline_preproc_DefaultMNI.cfg** config file defines the following preprocessing steps:

-functional_realign  
-functional_center  
-functional_art   
-functional_segment&normalize_direct  
-functional_smooth  
-functional_smooth (yes, smooth 2x)

Non-standard config files are located in /software/evlab17. To view descriptions of _all_ (default & non-default) preprocessing step options found in these config files, cd to /software/evlab17 in matlab and run "help evlab17_run_preproc".

To run preprocessing with a config file other than **pipeline_preproc_DefaultMNI.cfg**, you can enter the name of the config file as the 3rd argument in the [preprocess_PL2017.m](#high-level-script).

## evlab_run_preproc
evlab_run_preproc.m (in /software/evlab17) initiates preprocessing and is executed by the high-level [preprocess_PL2017.m](#high-level-script) script. If you need to run preprocessing without the high-level script, the function takes two arguments:

evlab17_run_preproc('full/path/to/subject/[data.cfg](#data-config-file), '[prepocessing config file](#preprocessing-config-file)')
