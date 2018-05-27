Para files define which experimental conditions were shown during which TRs in a scan. Para files include three (or more) fields:

#onsets  
This field includes two columns (separated by whitespace). The first column indicates time *in TRs*. The second column indicates the index of which condition was shown (index in reference to the #names field). 

#names  
This field includes the named of each condition in an experiment. The order of conditions in this field corresponds to the conditions indices used in the #onsets field. 

#durations   
This field includes the durations of each condition (in *TRs*) listed in the same order as they appear in the #names field. 

(OPTIONAL) #npmod
Enter '1' for each condition to be modeled 