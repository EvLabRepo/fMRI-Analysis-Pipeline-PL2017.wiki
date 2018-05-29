For standard preprocessing, use the high-level script **preprocess_PL2017.m** in /mindhive/evlab/u/Shared/ANALYSIS

Command: preprocess_PL2017(subject)   
Example: preprocess_PL2017('408_FED_20160617a_3T2_PL2017')

Output: nii, motion and scripts folders

**preprocess_PL2017.m** automatically generates the [run_summary.txt](Run-summary) file summarizing runs & experiments and the [data.cfg](#data-config-file) file used for preprocessing, then executes the **evlab_run_preproc.m**, script using the steps defined in the standard **pipeline_preproc_defaultMNI.cfg** config file.

To run a non-standard type of preprocessing, you need to use a [different preproc config file](preproc-config-file).


# Functional runs

## Data config file
