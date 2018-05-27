The standard **pipeline_preproc_defaultMNI.cfg** defines the following preprocessing steps:

-functional_realign  
-functional_center  
-functional_art   
-functional_segment&normalize_direct  
-functional_smooth  
-functional_smooth

Non-standard preprocessing config files are located in /software/evlab17. To view descriptions of _all_ (default & non-default) preprocessing step options found in these config files, cd to /software/evlab17 in matlab and run "help evlab17_run_preproc".

To run preprocessing with a config file other than **pipeline_preproc_defaultMNI.cfg**, you will need to manually create the data.cfg and then execute **evlab_run_preproc.m**.