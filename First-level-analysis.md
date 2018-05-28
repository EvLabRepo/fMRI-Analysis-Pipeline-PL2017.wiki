First cat then para...

Run first-level analyses using the high-level script firstlevel_PL2017.m in /mindhive/evlab/u/Shared/ANALYSIS

Command: firstlevel_PL2017(subject,experiment)

e.g. firstlevel_PL2017('408_FED_20160617a_3T2_PL2017', 'langlocSN')

Output: firstlevel_<<experiment>experiment> folder

This command automatically generates the [model config file](model-config-file) used in first-level analyses, then executes the evlab_run_model.m, script using the steps defined in the standard pipeline_preproc_defaultMNI.cfg config file.

To run a non-standard type of preprocessing, you need to use a different preproc config file.