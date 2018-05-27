Run preprocessing using the high-level script 'preprocess_PL2017.m' in /mindhive/evlab/u/Shared/ANALYSIS


Command: preprocess_PL2027(subject,functional_runs)


e.g.preprocess_PL2017('408_FED_20160617a_3T2_PL2017',[ 3 7 9 11 13 15 17 21 23])

This command automatically generates data.cfg file used for preprocessing and run_summary.txt file summarizing runs and experiments, then executes evlab_run_preproc.m script using the **standard pipeline_preproc_defaultMNI.cfg** config file.

Output: nii, motion and scripts folders