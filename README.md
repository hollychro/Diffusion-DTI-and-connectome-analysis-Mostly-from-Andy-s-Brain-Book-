# Diffusion-DTI-and-connectome-analysis-Mostly-from-Andy-s-Brain-Book-
TAKEN HEAVILY FROM ANDY'S BRAIN BOOK (https://andysbrainbook.readthedocs.io/en/latest/index.html). From raw AP and PA data to DTI WM, GM and midbrain DTI metrics and connectomes. Including analysis for connectomes.

Scripts adapted from: https://andysbrainbook.readthedocs.io/en/latest/MRtrix/MRtrix_Course/MRtrix_09_Scripting.html
Helpful information: https://andysbrainbook.readthedocs.io/en/latest/MRtrix/MRtrix_Course/MRtrix_00_Diffusion_Overview.html

3 scripts that (1) run pre-processing, GM/WM segmentation and DTI metrics, (2) QC checks, (3) extract connectomes. fsl_anat output required.

Any scripts in the .sh format being run through a virtual machine or WSL may need a dos2unix conversion e.g. "dos2unix 01_Getting_connectomes_script.sh".

------ 01 info ------
You will need: #1) The raw diffusion image; #2) The image acquired with the reverse phase-encoding direction; #3) AP bvecs; #4) AP bvals; #5) PA bvecs; #6) PA bvals; #7) The T1 anatomical image; #8) TotalReadoutTime; #) T1_fast_pve_1.nii.gz; #) T1_fast_pve_2.nii.gz; #) T1_biascorr.nii.gz; #) T1_biascorr_brain.nii.gz; #) T1_first_all_fast_firstseg.nii.gz

All files beyond #8 are outputs of fsl_anat. They do not need to be specified in the 'bash' command as they are all standardised outputs and therefore specific file names are written into the code.

"TotalReadoutTime" is gained from the AP .json file, labelled TotalReadoutTime. There is no unit conversion required.

DTI analysis is done using only shells of: 0, 1000

------ 02 info ------
Information is in command line. This script remains unchanged from Andy's Brain Book (https://andysbrainbook.readthedocs.io/en/latest/MRtrix/MRtrix_Course/MRtrix_09_Scripting.html).


------ 03 info ------
The only requirement is to add the subject label. This is used to input the T1 file and to correctly name output file.
Before running the whole script, check whether or not using the "mrtransform" helps or hinders coregistation.


------ 04 info ------
Simply an example of how to analyse the connectomes. This is more a GLM construction than diffusion-specific metric gathering.
Done in MATLAB - not FSL.
