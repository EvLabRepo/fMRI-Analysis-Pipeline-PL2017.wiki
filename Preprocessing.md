Run preprocessing using the high-level script **preprocess_PL2017.m** in /mindhive/evlab/u/Shared/ANALYSIS


Command: preprocess_PL2017(subject,functional_runs)

e.g.preprocess_PL2017('408_FED_20160617a_3T2_PL2017', [3, 7, 9, 11, 13, 15, 17, 21, 23])

Output: nii, motion and scripts folders

This command automatically generates the [data.cfg](data-config-file) file used in preprocessing and [run_summary.txt](Run-summary) file summarizing runs and experiments, then executes the **evlab_run_preproc.m**, script using the steps defined in the standard **pipeline_preproc_defaultMNI.cfg** config file.

To run a non-standard type of preprocessing, you need to use a [different preproc config file](preproc-config-file).

-functional_realign  
-functional_center  
-functional_art   
-functional_segment&normalize_direct  
-functional_smooth  
-functional_smooth

Other non-default preprocessing config (.cfg) files are located in /software/evlab17. To view descriptions of _all_ (default & non-default) preprocessing step options found in these config files, cd to /software/evlab17 in matlab and run "help evlab17_run_preproc".

To run preprocessing with a config file other than **pipeline_preproc_defaultMNI.cfg**, you will need to manually create the data.cfg and then execute **evlab_run_preproc.m**.