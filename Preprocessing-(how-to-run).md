Run preprocessing using the high-level script 'preprocess_PL2017.m' in /mindhive/evlab/u/Shared/ANALYSIS


Command: preprocess_PL2027(subject,functional_runs)

e.g.preprocess_PL2017('408_FED_20160617a_3T2_PL2017',[ 3 7 9 11 13 15 17 21 23])

Output: nii, motion and scripts folders

This command automatically generates data.cfg file used in preprocessing and run_summary.txt file summarizing runs and experiments, then executes the evlab_run_preproc.m script using the steps defined in the default **pipeline_preproc_defaultMNI.cfg** config file:

-functional_realign  
-functional_center  
-functional_art   
-functional_segment&normalize_direct  
-functional_smooth  
-functional_smooth

 (detailed info on these and other steps available in non-default preproc*.cfg files in [run options](https://github.com/EvLabRepo/fMRI-Analysis-Pipeline-PL2017/wiki/Preprocessing-(run-options))).

