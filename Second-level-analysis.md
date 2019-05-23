If you don’t have it already, create a toolbox folder in your personal directory.
Personalize the toolbox script (see below) for your project, and save it within that folder.

In the toolbox script:
* experiment(1) refers to the experiment that will define the areas in which you are constraining the analysis of your critical task. Usually, that’s the langloc task, so *make sure you have the first levels* of the langloc done before proceeding. 
* experiment(2) refers to the critical experiment you are running, and you’ll have run the first levels before

Things you need to change in the script
* in experiments struct:
	* subject names, and make sure they are introduced in the same order
	* name of experiment 2
	* pwd2 - working directory of the critical task
* in ss struct:
	* swd - change the name of the directory where your data will be saved
	* EffectOfInterest_contrasts
* if you are not doing the analysis within the language fROIs, you have to also change
	* EffectOfInterest_contrasts
		* in experiments struct
			* pwd2 - folder with your localizer data
		* in ss struct
			* Localizer_contrasts
			* ManualROIs


experiments(1)=struct(...
    'name','loc',...% language localizer 
    'pwd1','/mindhive/evlab/u/Shared/SUBJECTS/',...  % path to the data directory
    'pwd2','firstlevel_langlocSN',... % path to the first-level analysis directory for the lang localizer
    'data',{{ ...
        '212_KAN_evDB_20140303c'
        '365_FED_20170120a_3T2'
        '382_FED_20160407a_3T2'
        '407_FED_20160616a_3T2'
        '430_FED_20170426d_3T2'
        '473_FED_20161102a_3T1'
        '498_FED_20161121a_3T1'
        '541_FED_20170203b_3T2'
        '551_FED_20170412a_3T2'
        '555_FED_20170426c_3T2'
        '558_FED_20170320a_3T2'
        '559_FED_20170320c_3T2'
        '582_FED_20170420a_3T2'
        '584_FED_20170421a_3T2'
        '602_FED_20170526b_3T2'
        }}); % subject IDs
experiments(2)=struct(...
    'name','crit',...% non-lang expt
    'pwd1','/mindhive/evlab/u/Shared/SUBJECTS/',...
    'pwd2','firstlevel_Nlength_con',...  % path to the first-level analysis directory for the critical task
    'data',{{...
        '212_FED_20170322a_3T2'
        '365_FED_20170510a_3T2'
        '382_FED_20170320d_3T2'
        '407_FED_20170320b_3T2'
        '430_FED_20170523b_3T2'
        '473_FED_20170606a_3T2'
        '498_FED_20170510b_3T2'
        '541_FED_20170523d_3T2'
        '551_FED_20170420b_3T2'
        '555_FED_20170426c_3T2'
        '558_FED_20170320a_3T2'
        '559_FED_20170320c_3T2'
        '582_FED_20170628a_3T2'
        '584_FED_20170421a_3T2'
        '602_FED_20170522c_3T2'
        }}); % important that this is the same order as above

localizer_spmfiles={};
for nsub=1:length(experiments(1).data),
    localizer_spmfiles{nsub}=fullfile(experiments(1).pwd1,experiments(1).data{nsub},experiments(1).pwd2,'SPM.mat');
end

effectofinterest_spmfiles={};
for nsub=1:length(experiments(2).data),
    effectofinterest_spmfiles{nsub}=fullfile(experiments(2).pwd1,experiments(2).data{nsub},experiments(2).pwd2,'SPM.mat');
end

ss=struct(...
    'swd','/mindhive/evlab/u/msieg/toolbox_Nlength_con_n15',...   % output directory
    'EffectOfInterest_spm',{effectofinterest_spmfiles},...
    'Localizer_spm',{localizer_spmfiles},...
    'EffectOfInterest_contrasts',{{ ...
      'cond1' 'cond2' 'cond4' 'cond6' 'cond12'
}},...    % contrasts of interest; here you just indicate the names of the four conditions
    'Localizer_contrasts',{{'S-N'}},...                     % localizer contrast 
    'Localizer_thr_type','percentile-ROI-level',...  % appendix F, paper by Alfonso & Ev, 2012, has all the options
    'Localizer_thr_p',0.1,... % proportion, not actually significance level (what proportion of ROI will be used, IF localizer_thr_type is percentile-ROI-level
    'type','mROI',...                                       % can be 'GcSS', 'mROI', or 'voxel'
    'ManualROIs','/users/evelina9/fMRI_PROJECTS/ROIS/LangParcels_n220_LH.img',... % predefined, this is the one we usually use, ask beforehand
    'model',1,...    % can be 1 (one-sample t-test), 2 (two-sample t-test), or 3 (multiple regression), usually 1
    'estimation','OLS',... % basically always use, ordinary least squares, as opposed to ReML
    'overwrite',true,... % clears stuff from earlier toolbox analyses
    'ask','missing');    % can be 'none' (any missing information is assumed to take default values), 'missing' (any missing information will be asked to the user), 'all' (it will ask for confirmation on each parameter)
ss=spm_ss_design(ss);    % see help spm_ss_design for additional information
ss=spm_ss_estimate(ss);  % can be found in /software/spm_ss

% spm_ss_display and spm_ss_results allow you to interface with your
% results and visualize things
% spm_ss_watershed lets you visualize that probabilistic hilly space