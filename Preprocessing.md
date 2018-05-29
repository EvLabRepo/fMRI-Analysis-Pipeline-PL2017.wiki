For standard preprocessing, use the high-level script **preprocess_PL2017.m** in /mindhive/evlab/u/Shared/ANALYSIS

Command: preprocess_PL2017(subject,[Functional-runs5](https://github.com/EvLabRepo/fMRI-Analysis-Pipeline-PL2017/wiki/Preprocessing#functional-runs5))

e.g.preprocess_PL2017('408_FED_20160617a_3T2_PL2017', [3, 7, 9, 11, 13, 15, 17, 21, 23])

Output: nii, motion and scripts folders

This command automatically generates the [data.cfg](data-config-file) file used in preprocessing and [run_summary.txt](Run-summary) file summarizing runs and experiments, then executes the **evlab_run_preproc.m**, script using the steps defined in the standard **pipeline_preproc_defaultMNI.cfg** config file.

To run a non-standard type of preprocessing, you need to use a [different preproc config file](preproc-config-file).


# Functional-runs

ay

# Functional-runs

ay
# Functional-runs

ay

# Functional-runs

ay

# Functional-runs5

ay

