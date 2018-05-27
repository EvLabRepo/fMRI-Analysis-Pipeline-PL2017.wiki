Para files define which experimental conditions were shown during which TRs in a scan. A standard para file include three fields:

#onsets  
This field includes two columns (separated by whitespace). The first column indicates time *in TRs*. The second column indicates the index of which condition was shown (index in reference to the #names field). 

#names  
This field includes the named of each condition in an experiment. The order of conditions in this field corresponds to the conditions indices used in the #onsets field. 

#durations   
This field includes the durations of each condition (*in TRs*) listed in the same order as they appear in the #names field. 

e.g. the following (mini) para file for a functional scan where TR=2s, the 'Sentences' condition is shown for a duration of 10s at time 0 and time 30s, and the 'Pictures' conditions is shown for a duration of 10s at time 10s and time 20s. 

#onsets  
0 1  
5 2  
10 2  
15 1 

#names   
Sentences Pictures 

#Durations  
5 5