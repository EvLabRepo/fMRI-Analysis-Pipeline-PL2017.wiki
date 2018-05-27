The data.cfg file is used in preprocessing. If you run preprocessing using the [high-level script](Preprocessing), the data.cfg file will be created automatically. Otherwise, you must create it yourself. 

An example data.cfg file can be downloaded [here](https://www.dropbox.com/s/gi23uzge0yc9q4b/data.cfg.rtf?dl=1)

The data.cfg file contains three fields:

#dicoms  
path/to/dicom/func_run1  
path/to/dicom/func_run1
etc.

#functionals  
5 7 9 11 etc.

#RT (TR)  
2 (unless you use a TR other than 2)
