# Short Version 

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


# Long version - SPM_SS Toolbox documentation

## What you need before running the spm_ss analyses:

a. All the individual participants’ data should be analyzed, so that each participant has a directory associated with him/her with one or more firstlevel_* results directory.

b. The spm_ss toolbox needs to be downloaded and added to your matlab path.

The key feature of the analyses implemented in the spm_ss toolbox is the use of individual participants’ activation maps in the analyses, as described in more detail below.

## How to choose the right kind of analysis (mROI vs. GcSS*)?

* The toolbox also has an option for a third analysis (type = voxel), but we here focus on the two most common types: mROI and GcSS.
[Here is a brief description of the voxel-type analysis: This analysis is equivalent to an mROI analysis that considers small spherical ROIs centered at each voxel. This analysis asks where in the brain are activations spatially consistent across subjects, except that in contrast to the standard analysis the subject-specific method softens the assumption of perfect inter-subject coregistration (by testing hypotheses at or near a coordinate in normalized space, instead of exactly at a given coordinate in normalized space). The output of this analysis are whole-brain activation maps.]

The key question for deciding whether to use an mROI or a GcSS (a.k.a. GSS) analysis type is whether you already have a parcel or a set of “parcels” that you would like to use (i.e., whether you know where to expect activation for your localizer contrast).

The parcels file should be an analyze (*.img/.hdr) or niftiy (*.nii) image containing natural numbers, each number referring to a single ROI (e.g., a volume containing 1’s for voxels within ROI#1, 2’s for voxels within ROI#2, and 0’s otherwise). These parcels will serve as spatial constraints, or “search spaces”, for defining subject-specific functional ROIs (fROIs).

A parcels file can be created in several different ways:
	via a GcSS analysis (as described in Fedorenko et al., 2010);
	using an anatomical atlas (see Fedorenko et al., 2013, for an example of using anatomical parcels);
	using coordinates for an activation peak from an earlier study and creating e.g., a spherical ROI around it (which can be done using the wfu_pickatlas tool (http://fmri.wfubmc.edu/software/pickatlas).

A number of parcel files are available for download from the evlab.mit.edu website, including:
	parcels for high-level language processing regions and their right-hemisphere homologs (including the parcels originally reported in Fedorenko et al., 2010, and an updated version based on a probabilistic map from 220 subjects);
	parcels for high-level visual regions (i.e., face-, body-, scene-, object-selective regions, as reported in Julian et al., 2012);
	parcels for the fronto-parietal domain-general multiple demand (MD) regions;
	parcels for the default mode regions, which can also be used to define the regions of the social network
	parcels for the articulation regions

So, the argument ‘type’ should be set to ‘mROI’ if you have a parcels file you would like to use, and to ‘GcSS’ if you do not have spatial priors on where activation should be observed.

Type = mROI
‘mROI’ is an ROI-based analysis where a parcel or a set of parcels is intersected with individual participants’ activation maps and the responses are examined to some set of conditions. It is important to understand that you don’t necessarily need a separate “localizer” experiment to perform this analysis (although having a localizer experiment is common). In particular, as long as you have multiple runs in your experiment (and if you don’t, you could manually divide your run in half), you can use a portion of your data to define the fROIs, and the left-out portion to examine the responses to the same conditions, thus taking advantage of these powerful an analyses that will increase your sensitivity and functional resolution (Nieto-Castañon & Fedorenko, 2012). (In fact, this is what we do to “validate” our localizers in each dataset we analyze.)

The way the toolbox is set up, if you specify the same data to be used for the localizer and effect-of-interest contrasts (see more details below), an across-runs cross-validation will be performed (see Nieto-Castañon & Fedorenko, 2012). However, you can also manually divide your data by e.g., defining your contrasts for odd-numbered and even-numbered runs separately. The important thing is to use independent portions of the data for fROI definition and response estimation (e.g., Kriegeskorte et al., 2009).
 
Type = GcSS (a.k.a. GSS)
‘GcSS’ is a whole-brain ROI-based analysis where ROI volumes are automatically defined based on the activation patterns observed across subjects. This analysis is appropriate when the researcher does not have spatial priors on where to expect to observe activations.  This analysis asks where in the brain are activations spatially consistent across subjects, and is thus a powerful alternative to the traditional random-effects voxel-level analysis (Blank et al., in preparation).

Each spm_ss script can be thought of as consisting of three parts:

	Setting up the experiments structure
	Selecting the data to be used for defining the fROIs (localizer contrast(s)) and for estimating their responses (effect-of-interest contrast(s))
	Setting up the analysis structure

## How to set up the experiments structure?

‘experiments’ is an array of structs. Each element (struct) of the array represents one experiment.  The first element should be the localizer experiment, and the second should be the main, or critical, experiment.  If you are only using one experiment (so, if there is not a localizer), there is no need to make a second element of this array.

This analysis assumes that each subject’s data can be found on a path that is formatted as follows: /path/to/data/subjectID/firstlevel_exptName.  This is nicely broken down within the experiments structure.

For each structure, the following fields are required:
	experiments(i).pwd1: this corresponds to /path/to/data/ above, and is simply a string representing where to find the subject directories.  These will be joined using fullfile(), so the last ‘/’ is optional.
	experiments(i).pwd2: this corresponds to firstlevel_exptName above.  It is a string that tells the analysis where to find the first-level output from SPM (within the subject’s directory).
	experiments(i).data: this is a cell array that corresponds to subjectID.  Each element within the cell array is a string representing the subject ID, as found within the data directory.  Important: If you have more than one experiment, the subjects must be listed in the same order between experiments.  Thus, experiments(1).data{1} must be the same subject as experiments(2).data{1}, otherwise the localizer information from one subject will be used to analyze the critical contrast from a different subject and your data will be invalid).
An optional additional field is name: this is for the sake of the readability of the code, and it describes the purpose of that experiment.  We use ‘loc’ for experiments(1), and ‘crit’ for experiments(2).

## How to select the data to be used for defining the fROIs and for estimating their responses?

*** fill this in***
mention that when running a GcSS analysis you always need to have the loc and eoi contrasts be identical (e.g., both ‘S-N’)

## How to set up the analysis structure?

This is the part of the script that starts with:
ss=struct(...

and ends with:
);

In between are a number of arguments whose values need to be specified. We now go through the arguments, their possible values, and the justification for choosing different values.

Arguments:
General
type: string, This argument can take one of three values.  What determines this choice is discussed above
	mROI
	GcSS
	voxel

swd: string, path.  This argument is the directory for the output of the analysis files
	Running spm_ss analyses will also create some additional files in the participants’ first-level data directories.

When selecting by contrast names (default):
	Are the effect of interest and localizer contrasts defined in different SPM.mat files (for the same subjects)?
	General: 
	This will be a cell array of strings, where each string is a path leading to an SPM.mat file.  
	One element per subject, such that ss.<spm_paths_field>{nsubject} is a string pointed to a 1st-level SPM.mat file
	YES
	files_spm
	NO
	EffectOfInterest_spm: Put the SPMs for the effect of interest (main experiment) here.
	Localizer_spm: Put the SPM file paths for the localizer experiment here.  It’s very important that the subjects line up between these two files.
	If you have multiple contrasts (from different experiments) that you would like to use, add these as new rows.  
	If you have multiple localizer contrasts from different experiments (e.g. the conjunction of language and MD activation), you can do ss.Localizer_spm{nconjunction,nsubject}
	If you have multiple effect of interest contrasts from different experiments, you can do ss.EffectOfInterest_spm{neffect,nsubject}
	EffectOfInterest_contrasts: Cell array, strings for effect of interest contrast names.  These must match the names found in the SPM files for these experiments.
	ss.EffectOfInterest_contrasts{neffect} is a char array containing one or several 1st level contrast names
	If you are doing manual cross-validation, use ss.EffectOfInterest_contrasts{ncrossvalid,neffect} and the toolbox will perform cross-validation across these partitions.
	It should also be noted that the toolbox will automatically check to see whether the Localizer and Effect of Interest contrasts are orthogonal – if they aren’t, the toolbox will create and estimate new contrasts.  The new contrasts will be cross-validated across sessions
	Localizer_contrasts: Cell array, strings for localizer contrast names.  These must match the names found in the SPM files for these experiments.
	ss.Localizer_contrast{neffect} is a char array containing one or several 1st level contrast names. 
	 If multiple localizer contrasts are listed, the toolbox will perform a conjunction of the individual localizer contrasts. 
	 You can use the prefix not- before a valid contrast name to use exclusive conjunction.
	If you are doing manual cross-validation, use ss.Localizer_contrasts{ncrossvalid,neffect} and the toolbox will perform cross-validation across these partitions.
	It should also be noted that the toolbox will automatically check to see whether the Localizer and Effect of Interest contrasts are orthogonal – if they aren’t, the toolbox will create and estimate new contrasts.  The new contrasts will be cross-validated across sessions
	Localizer_thr_type: Cell array, one element for each first-level localizer mask.  It determines the correction for multiple comparisons for the first-level voxel-based analysis used to define the localizer mask
	‘FDR’(default): false discovery rate
	‘FWE’: family-wise error, similar to the options built into SPM.
	‘none’: uncorrected
	‘percentile-whole-brain’: Instead of selecting voxels based on their absolute voxel-level statistics, use only their values relative to the rest of the brain.  This selects a fixed percentage of voxels within each ROI as the localizer mask for each subject.
	‘nvoxels-whole-brain’: This option allows you to select a fixed number of most responsive voxels across the whole brain.
	‘percentile-ROI-level’: Similar to percentile-whole-brain, but selects relative to the rest of the ROI.
	‘nvoxels-ROI-level’: This option allows you to select a fixed number of most responsive voxels within the parcel.
	‘automatic’: This option represents some of our ongoing research (as of the paper, 2012).  The analyses from the previous paper suggested that sensitivity of the subject-specific analyses were related to the “area under the curve” product β_w (1-α_w), where β_w and α_w represent the localizer false positive threshold (expressed as a false-discovery rate) and power, respectively.  This option finds the “optimal” false-discovery rate threshold that empirically maximizes this product for each study.
	Localizer_thr_p: Localizer threshold value.  Units aren’t necessarily in terms of p-value, it depends on the value of localizer_thr_type:
	‘FDR’: False discovery rate threshold value that should be used to create the localizer masks
	‘FWE’: 
	‘none’: 
	‘percentile-*’: What percentage of the voxels in the brain will be used (e.g. setting it to 0.1 would select top 10% of most responsive voxels)
	‘nvoxels-*’ : This parameter should be set to some value between 1 and n, where n is the max number of voxels within a parcel (ROI-level) or within the whole brain (for whole-brain)
	‘automatic’:  The optimal FDR-corrected threshold level (maximizing the expected results sensitivity) is used, this field is disregarded.

When selecting by contrast files (i.e. ss.files_selectmanually=1)
Arguments common to both mROI and GcSS:

	‘type’
This argument can take one of three values:
	‘mROI’
	‘GcSS’
	‘voxel’

	What determines this choice is discussed above.

	EffectOfInterest: Cell array of effects-of-interest contrast files
	ss.EffectOfInterest{nsubject}{neffect,ncrossvalid} is a char array containing a con*.img contrast file
	Localizer: Cell array of mask files
	ss.Localizer{nsubject}{ncrossvalid} is a char array containing a mask*.img contrast file.
	ss.Localizer{nsubject}{i} and ss.Localizer{nsubject}{j} should be mutually orthogonal for all i and j, forming a partition
	ss.Localizer{nsubject}{i} should be orthogonal to  ss.EffectOfInterest{nsubject}{j} for all i

ExplicitMasking: string, path. This is the path to an explicit mask image.
	Optional, default value is []
	Only voxels where the mask takes values above 0 will be considered in any analysis.
	You can specify an image file (for example the thresholded group-level results image).  The ROI analyses will be restricted to the intersection of the subject-specific masks, the ROIs volume, and the explicit mask.

Xxx

***for localizer contrasts, talk about the options of using a signlesingle contrast, multiple contrasts from the same experiment, negated contrasts, multiple contrasts from different experiments, etc.

Arguments specific to mROI:

ManualROIs (for type == ‘mROI): string, path.  This is the manually-defined ROI file name.
	This should be an ‘analyze’ or nifti image containing natural numbers, each number referring to a single ROI (e.g. a volume containing 1’s for voxels within ROI#1, 2’s for ROI#2, 0’s otherwise).
xxx

'ManualROIs'

smooth (for type == ‘GcSS’ or type == ‘voxel’): integer.  This is the smoothing kernel (FWHM, in mm).
	For type GcSS this parameter defines the smoothing kernel used to smooth the estimated inter-subject overlap map to improve the parcellation.
	For voxel-based analysis this amount of smoothing determines the smoothing-equivalent kernel h

overlap_thr_vox (for type == ‘GcSS’): integer.  This parameter defines the overlap threshold (i.e. minimum proportion of subjects showing an effect in each voxel) when empirically estimating the parcels of interest.
	Optional, default = 0.10
	This constrains the extent of your parcels.  For example, by setting the threshold to 0.1, you can eliminate voxels from the overlap map where fewer than 0.10 of the subjects show activation.
	Researchers tend to overestimate the extent of voxel-level inter-subject overlap.  In our experience, the overlap typically doesn’t exceed ~0.70, and for most voxels it is considerably lower.  As a result, we recommend using unthresholded, or liberally thresholded, overlap maps

overlap_thr_roi (for type == ‘GcSS’ or type == ‘mROI’): integer.  This ROI-level overlap threshold limits which areas (for voxel-based analyses) or ROIs (for ROI-based analyses) are considered in the results of the subject-specific analyses.
	Optional, default 0.5
	This threshold represents the minimum proportion of subjects that need to show any significant localizer effect within an ROI (for ROI-based analyses) or within a particular-sized sphere around a voxel (for voxel-based analyses) in order for this area (ROI or voxel) to be considered in the display of the analysis results.
	There may be some subjects that don’t show any localizer effects within an ROI or near a voxel, depending on the localizer threshold.  This parameter is to allow researchers to disregard ROIs/voxels where only a small subset of the population shows a given effect.  
	Effectively, researchers are choosing the minimum proportion of the population that they wish their inferences to apply to.  When interested in effects that are widely prevalent in the population, choose a relatively large ROI-level overlap threshold (e.g. 0.8-0.9).  If you’re looking for something that’s a bit more exploratory, or effects that may apply to a smaller proportion of the population, choose a relatively small low ROI-level overlap threshold (e.g. 0.1).

overwrite: logical (1/0).  If true, overwrites localizer files if they exist.

model: integer, what between-subjects model to use.  One of the below:
	1 - one-sample t-test (e.g. for single-group analyses)
	2 - two-sample t-test (e.g. for analyses comparing two subject groups)
	3 - multiple regression (e.g. for ANOVA or correlation analyses)
	This field is disregarded if the design matrix ss.X below is defined)

estimation: string, which between-subjects model estimation type to use.  Options:
	‘ReML’ (default): Restricted Maximum Likelihood estimation, weighted averaging
	This option implements a linear mixed model, or mixed-effects analysis.  This is typically considered more robust than a pure random-effects analysis, particularly for first-level data that can be expected to show varying estimation error across subjects.  The actual weight values are derived as a function of the number of voxels active for each subject, and the function relating to the number of active voxels and the weight values is specific to each ROI and is estimated via a maximum likelihood fit, as the optimal form for this function depends on the within- and between-subject variances, which aren’t known a priori and must be estimated.  These weights are reported in the *data*.csv file (under a subheading “Weights”).
	Using this option will lead to degrees of freedom being non-integer numbers
	‘OLS’: Ordinary least squares estimation, straight averaging.

X: Between-subjects design matrix [nsubjects, nregressors]

Xname: Cell array of between-subjects regressor names [nregressors] Arguments specific to GcSS:


C: array of structures, contrast information
	C(k).between: between-subjects contrast(s) vector/matrix, [m, nregressors]
	C(k).within: within-subjects contrast(s) vector/matrix, [n, neffects]
	C(k).name: contrast name

ask: string, gui interaction level.  Options
	‘none’ – any missing information is assumed to take default values
	‘missing’ – any missing information will be asked from the user
	‘all’ – it will ask for confirmation on each parameter
xxx

NB: elaborate on the when you might want a new set of parcels; how many subjs you need etc.

** Maybe explain what each file does, or describe how each function contributes to the workflow

'ask','missing');                                       % can be 'none' (any missing information is assumed to take default values), 'missing' (any missing information will be asked to the user), 'all' (it will ask for confirmation on each parameter)

TODO: talk through the output structures of each key type of analysis

### Copied from spm_ss_design documention:
% Fields of ss structure:
%
% ss.swd                Directory for output analysis files
% ss.type               Type of subject-specific analysis ('voxel': voxel-based; 'GcSS': ROI-based (automatically-defined); 'mROI': ROI-based (manually-defined)) 
% ss.n                  Number of subjects
% (when selecting by contrast names; default)
%    ss.files_spm                    cell array of SPM.mat files (one per subject; ss.files_spm{nsubject} is a string pointing to a 1st-level SPM.mat file); alternatively you can use the fields: ss.EffectOfInterest_spm and ss.Localizer_spm if the effect of interest and localizer contrasts have been defined in different SPM.mat files (for the same subjects). In addition, in the case of multiple localizer contrasts (conjunction) or multiple effect of interest contrasts resulting from different experiments ss.Localizer_spm{nconjunction,nsubject} and EffectOfInterest_spm{neffect,nsubject} can be used to point to each contrast-specific subject-specific SPM.mat file.
%    ss.EffectOfInterest_contrasts   cell array of Effects-of-interest contrast names (ss.EffectOfInterest_contrasts{neffect} is a char array containing one or several 1st-level contrast name(s); for manual cross-validation use ss.EffectOfInterest_contrasts{ncrossvalid,neffect} and the toobox will perform cross-validation across these partitions) 
%    ss.Localizer_contrasts          cell array of localizer contrast names (ss.Localizer_contrast{nconjunction} is a char array containing one or several 1st-level contrast names (multiple localizers will perform a conjunction of the individual localizer contrasts; use the prefix -not before a valid contrast name to use exclusive conjunction); for manual cross-validation use ss.Localizer_contrast{ncrossvalid,nconjunction} and the toobox will perform cross-validation across these partitions)
%      note: (automatic cross-validation) the toolbox will automatically check the orthogonality between the Localizer and effects of interest contrasts. If these are found not to be orthogonal the toolbox will create and estimate new (now orthogonal) contrasts by partitioning the selected contrasts across sessions
%    ss.Localizer_thr_p              vector of false positive thresholds for each first-level localizer mask (default .05) note:if ss.Localizer_thr_type='automatic' the optimal FDR-corrected threshold level (maximizing the expected results sensitivity) is used (and this field is disregarded)   
%    ss.Localizer_thr_type           cell array of multiple comparisons correction types for each first-level localizer mask ('FDR','FWE','none','percentile-whole-brain','percentile-ROI-level','automatic') (default 'FDR')
% (when selecting by contrast files; i.e. ss.files_selectmanually=1)
%    ss.EffectOfInterest   cell array of Effects-of-interest contrast names (ss.EffectOfInterest{nsubject}{neffect,ncrossvalid} is a char array containing a con*.img contrast file)  
%    ss.Localizer          cell array of mask files (ss.Localizer{nsubject}{ncrossvalid} is a char array pointing to a mask *.img file, NOTE: that the contrasts ss.Localizer{nsubject}{i} and ss.Localizer{nsubject}{j} should be mutually orthogonal for all i and j -forming a partition- and also ss.Localizer{nsubject}{i} should be orthogonal to ss.EffectOfInterest{nsubject}{i} for all i)
% ss.ExplicitMasking    explicit mask file name (only voxels where the mask takes values above 0 will be considered in any analysis; default [])
% ss.ManualROIs         (for ss.type=='mROI') manually-defined ROI file name (ROI image should contain integer numbers, from 1 to m, where m is the number of ROIs)
% ss.smooth             (for ss.type=='voxel' or ss.type=='GcSS') Smoothing kernel (FWHM mm) (note: for automatically-defined ROIs this amount of smoothing is applied to the overlap map before applying a watershed partitioning; for voxel-based analyses this amount of smoothing determines the smoothing-equivalent kernel h)
% ss.overlap_thr_vox    (for ss.type=='GcSS') voxel-level minimal proportion of subjects overlap when constructing ROI parcellation (default .10) 
% ss.overlap_thr_roi    (for ss.type=='GcSS'|ss.type=='mROI') roi-level minimal proportion of subjects overlap when reporting ROI results (default .5) 
% ss.overwrite          1/0 overwrites localizer files if they exist (default 0)
% ss.model              Between-subjects model type (1: one-sample t-test; 2: two-sample t-test; 3: multiple regression) (note: this field is disregarded if the design matrix ss.X below is directly defined) 
% ss.estimation         Between-subjects model estimation type ('ReML','OLS') (Restricted Maximum Likelihood estimation vs. Ordinary Least Squares estimation; default 'ReML')
% ss.X                  Between-subjects design matrix [nsubjects,nregressors]
% ss.Xname              Cell array of Between-subjects regressor names [nregressors]
% ss.C                  Array of structures containing contrast information
% ss.C(k).between       Between-subjects contrast(s) vector/matrix [m,nregressors]
% ss.C(k).within        Within-subjects contrast(s) vector/matrix [n,neffects]
% ss.C(k).name          Contrast name 
% ss.ask                gui interaction level: 'none' (any missing information is assumed to take default values), 'missing' (any missing information will be asked to the user), 'all' (it will ask for confirmation on each parameter)
% 
% spm_ss_display and spm_ss_results allow you to interface with your
% results and visualize things
% spm_ss_watershed lets you visualize that probabilistic hilly space