## How to run

For standard preprocessing, use the high-level script **preprocess_PL2017.m** in /mindhive/evlab/u/Shared/ANALYSIS

Command: preprocess_PL2017(subject)   
Example: preprocess_PL2017('408_FED_20160617a_3T2_PL2017')

Output: nii, motion and scripts folders

**preprocess_PL2017.m** automatically generates the [run_summary.txt](Run-summary) file summarizing runs & experiments and the [data.cfg](#data-config-file) file used for preprocessing, then executes the **evlab_run_preproc.m**, script with the steps defined in the standard **pipeline_preproc_defaultMNI.cfg** config file.

To run a non-standard type of preprocessing, you need to use a [different preproc config file](preproc-config-file).



## Data config file

The data.cfg file points to the functional dicoms and lists the indices of functional runs. If you run preprocessing using the [high-level script](#how-to-run), the data.cfg file will be created automatically by pulling functional runs from run_summary.txt. Otherwise, you must create it yourself ([example](https://www.dropbox.com/s/gi23uzge0yc9q4b/data.cfg.rtf?dl=1))

The data.cfg file contains three fields:

#dicoms  
path/to/dicom/func_run1   
path/to/dicom/func_run2   
etc.

#functionals  
5 7 etc.

#RT (TR)  
2 (unless you use a TR other than 2)
