# Tutorial

How to implement a (pre)processing pipeline in XCP with the outputs of fMRIprep and making use of parallel jobs in ADA LAVIS. 

## Requirements
### Singularity image
In order to be able to run XCP, similarly to fMRIprep, a singularity image must be available for use inside the cluster. The same version restriction applies, which means the image has to be created outside the cluster and uploaded to an accessible location (See [docker2singularity](https://github.com/singularityhub/docker2singularity)).

The pato to the singularity image available to the `egarza` group of ADA is:
`/mnt/MD1200B/egarza/sfernandezl/singimages/xcpengine-2019-09-03.img`

### fMRIprep
Although it is possible to run XCP with raw data, I would recommend highly use the preprocessed data of fMRIprep as input. At the moment of this tutorial, XCP only supports volume data. This means that the output of fMRIprep HAS to be either the native T1w space or the normalized images. 

### Data
XCP does not necessarily require the data to be organized in BIDS, but it is useful when creating the [Pipeline cohort file](https://xcpengine.readthedocs.io/config/cohort.html#cohortfile). 

The *cohort file* is a user-provided csv file with the subject metadata in `id` columns and the necessary paths. A different *cohort file* is needed for the anatomical and functional preprocessing. 

### Anatomical preprocessing
If the user only needs to preprocess the functional data, they can forego the anatomical preprocessing and go straight to `functional preprocessing`. 

Nonetheless, to make use of the full extent of some processing modules (i.e. Connectomics and networks), the anatomical preprocessing needs to be done beforehand. 

### Design
To run XCP, either the anatomical or functional preprocessing, the user has to specify the pipeline parameters with a [Pipeline design file](https://xcpengine.readthedocs.io/config/design.html#designfile). 

There are several pre-packaged pipeline designs available to be run *as-is* in the [GitHub repository](https://github.com/PennBBL/xcpEngine/tree/master/designs). 

![Available pipeline designs](https://xcpengine.readthedocs.io/_images/designs.png)

If needed, the parameters can be modified before running. 


***

In this tutorial, I will show how to run an anatomical and functional preprocessing with XCP. This can be followed straight after running and completing [fMRIprep preprocessing](https://github.com/lanirem/documentation/wiki/FMRIPREP-preprocessing).

## Anatomical preprocessing

In order to use custom templates later, I need to run the anatomical preprocessing before the functional pipeline. 

### Design file
The design file used for this tutorial is [`anat-antsct.dsn`](https://github.com/PennBBL/xcpEngine/blob/master/designs/anat-antsct.dsn). It is available inside the singularity image (`/XCPengine/designs/anat-antsct.dsn`) and the XCP repository. 

The design file was copied straight from the Github repo to a text file
`Data/sourcedata/designs/anat-antsct.dsn`

### Cohort file
For anatomical processing, the cohort file is quite minimal: a set of identifiers (named `id<i>`; where `<i>` is a non-negative integer) and the path to the subject's anatomical image `img` (the path can be either absolute or relative*). 

**Anatomical processing must occur after ''FMRIPREP'' and before functional processing; the image HAS to be in the subject' native space (T1w)**. 

**When using relative paths, the call to xcpEngine should include the -r flag with the path relative to the cohort paths** 

For the three subjects run with fMRIprep, the cohort file is saved in `Data/sourcedata/cohorts/AnatCohort.csv` and looks like this: 
```
id0,id1,img
sub-001,ses-t0,sub-001/anat/sub-001_desc-preproc_T1w.nii.gz¬
sub-001,ses-t1,sub-001/anat/sub-001_desc-preproc_T1w.nii.gz¬
sub-002,ses-t0,sub-002/anat/sub-002_desc-preproc_T1w.nii.gz¬
sub-002,ses-t1,sub-002/anat/sub-002_desc-preproc_T1w.nii.gz¬
sub-003,ses-t0,sub-003/anat/sub-003_desc-preproc_T1w.nii.gz¬
sub-003,ses-t1,sub-003/anat/sub-003_desc-preproc_T1w.nii.gz¬
```

### SGE script 
As with fMRIprep, a master bash script will be used to call the XCP singularity image in parallel jobs using SGE. 

The shebang, qsub arguments and modules can be reviewed in the [fMRIprep tutorial](https://github.com/lanirem/documentation/wiki/FMRIPREP-preprocessing). 

For the anatomical preprocessing, I've seen that a high available memory (`21G`) is required to avoid any errors. The only module needed is `singularity/2.2`. 

#### Environmental variables
Just as with fMRIprep, the relevant path to the directories and files used will be saved as environmental variables. These directories/files are: 
* Singularity image
* Working (`tmp`) directory
* In (fMRIprep) directory (for the relative paths in cohorts)
* Out directory
* Cohort file
* Design file

#### Parallelization and temporal cohorts
Because of the way XCP works, running the jobs parallelly is a little messier than with fMRIprep. In this case, individual cohort files must be created from the original cohort file for every subject (and session, if applicable). 

For this, I extract the first line with the headers of the csv to a temporal csv for each job and append the line relative to the SGE_TASK_ID of the job. 

I prefer to leave the temporal cohorts files in case of crashing for easier debugging, but a call to `rm` can be used at the end of the script to delete them after each job. 

#### Singularity call 
Similarly to fMRIprep, `xcpEngine` is called from within singularity (mounting `/mnt` with the `-B` option). The following options are needed: 
* Cohort: `-c`
* Design: `-d`
* Data directory: `-r`
* Working directory: `-i`
* Out directory: `-o`

#### Full example
```
#! /bin/bash
#$ -S /bin/bash
#$ -N xcpEanat
#$ -V
#$ -l mem_free=25G
#$ -pe openmp 5
#$ -j y
#$ -wd /mnt/MD1200B/egarza/sfernandezl/logs/xcpEngine

## Modules
. /etc/profile.d/modules.sh
module load singularity/2.2

## Variables
HOME_DIR=/mnt/MD1200B/egarza/sfernandezl
OUT_DIR=${HOME_DIR}/Data/derivatives/XCP
TMP_DIR=${HOME_DIR}/tmp
FMRIPREP_DIR=${HOME_DIR}/Data/derivatives/fmriprep
SIMG=${HOME_DIR}/singImages/xcpengine-2019-09-03.img
FULL_COHORT=${HOME_DIR}/Data/sourcedata/cohorts/AnatCohort.csv
PIPELINE=${HOME_DIR}/Data/sourcedata/designs/anat-antsct.dsn

## TMP cohort file with 1 line
HEADER=$(head -n 1 $FULL_COHORT)
LINE_N=$( expr $SGE_TASK_ID + 1 )
LINE=$(awk -v LINE_N=$(($SGE_TASK_ID + 1)) 'NR==LINE_N' $FULL_COHORT)
TMP_COHORT=${FULL_COHORT/AnatCohort/tmpACohort-${SGE_TASK_ID}}
echo $HEADER > $TMP_COHORT
echo $LINE >> $TMP_COHORT

# random sleep so that jobs don't start at _exactly_ the same time
sleep $(( $SGE_TASK_ID % 10 ))

singularity run -B /mnt:/mnt \
    $SIMG \
    -c $TMP_COHORT \
    -d $PIPELINE \
    -o $OUT_DIR \
    -r $FMRIPREP_DIR \
    -i $TMP_DIR
```

***

## Functional preprocessing

Once the anatomical preprocessing is finished (~8 hours per subject/session), the functional jobs can be submitted. The process is similar to the anatomical processing. 

### Design File
There several readily available pipeline design files. In previous analysis, our lab has used the [36 parameter pipeline with scrubbing (Power et al, 2014)](https://github.com/PennBBL/xcpEngine/blob/master/designs/fc-36p_scrub.dsn), so that is the one I will implement in this tutorial. 

#### Modifying parameters of the pipeline 
Sometimes the user needs to change a specific parameter of the pipeline. In order to change the parameter, the user has to open de design file and modify the respective line in the section of the module. For more information about the modules and their parameters, see [the Modules section of the documentation](https://xcpengine.readthedocs.io/modules/index.html).

For example, one might have to specify the motion threshold* for scrubbing according to the level of motion found in the data. 
In this, the change would look like this:
```
###################################################################
# 2 CONFOUND2
###################################################################

confound2_rps[2]=1
confound2_rms[2]=0
confound2_wm[2]=1
confound2_csf[2]=1
confound2_gsr[2]=1
confound2_acompcor[2]=0
confound2_tcompcor[2]=0
confound2_aroma[2]=0
confound2_past[2]=0
confound2_dx[2]=1
confound2_sq[2]=2
confound2_custom[2]=
confound2_censor[2]=1
confound2_censor_contig[2]=1
##confound2_framewise[2]=fds:0.04,dv:2##    #This is the original line
confound2_framewise[2]=fds:0.25,dv:2        #This is the replacement
confound2_rerun[2]=1
confound2_cleanup[2]=1
```

*Scrubbing/censoring uses FD,RMS and/or DVARS to establish the threshold. The threshold $\tau$ is calculated by $fd(TR)=\tau$; so, with a TR of 2, $0.25*2=0.5mm$. For more info, see [Temporal censoring](https://xcpengine.readthedocs.io/modules/regress.html#temporal-censoring). 

### Cohort file

The cohort csv file used for the functional pipelines is similar to the anatomical one. The first line is the header with the identifiers `id<i>`, followed by the path to the output image from fMRIprep. 

If the user already ran the anatomical processing, like in our case, the cohort file also needs to specify the path fo the directory where the anatomical output exists under `antsct`. 

With our three subjects, the cohort file would look like this: 
```
id0,id1,img,antsct
sub-001,ses-t0,fmriprep/sub-001/ses-t0/func/sub-001_ses-t0_task-rest_space-T1w_desc-preproc_bold.nii.gz,XCP/sub-001/ses-t0/struc¬
sub-001,ses-t1,fmriprep/sub-001/ses-t1/func/sub-001_ses-t1_task-rest_space-T1w_desc-preproc_bold.nii.gz,XCP/sub-001/ses-t1/struc¬
sub-002,ses-t0,fmriprep/sub-002/ses-t0/func/sub-002_ses-t0_task-rest_space-T1w_desc-preproc_bold.nii.gz,XCP/sub-002/ses-t0/struc¬
sub-002,ses-t1,fmriprep/sub-002/ses-t1/func/sub-002_ses-t1_task-rest_space-T1w_desc-preproc_bold.nii.gz,XCP/sub-002/ses-t1/struc¬
sub-003,ses-t0,fmriprep/sub-003/ses-t0/func/sub-003_ses-t0_task-rest_space-T1w_desc-preproc_bold.nii.gz,XCP/sub-003/ses-t0/struc¬
sub-003,ses-t1,fmriprep/sub-003/ses-t1/func/sub-003_ses-t1_task-rest_space-T1w_desc-preproc_bold.nii.gz,XCP/sub-003/ses-t1/struc¬
```

### SGE script
I will follow the same procedure to parallelize than with the anatomical anatomical script. 
Just like that script, a high available memory (21G) is needed and the only module required is `singularity/2.2`/

#### Environmental variables
In the same way as before, the directories/files needed are:
* Singularity image
* Working (`tmp`) directory
* In (`derivatives`) directory* 
* Out directory
* Cohort file
* Design file

* **Because I'll be using as input both the functional image from fMRIprep and the XCP anatomical preprocessing, for the relative path I will use the `derivatives` (where both `fmriprep` and `XCP` are accesible) as the relative path.**

#### Parallelization and temporal cohorts
The same procedure for parallelization (extracting header and making a separate file for each line) is employed. 

#### Singularity call 
The call to `xcpEngine` and the options are exactly the same as before. 

#### Full example
```
#! /bin/bash
#$ -S /bin/bash
#$ -N xcpEfunc
#$ -V
#$ -l mem_free=30G
#$ -pe openmp 8
#$ -j y
#$ -wd /mnt/MD1200B/egarza/sfernandezl/logs/xcpEngine

. /etc/profile.d/modules.sh
module load singularity/2.2

## Variables
HOME_DIR=/mnt/MD1200B/egarza/sfernandezl
OUT_DIR=${HOME_DIR}/Data/derivatives/XCP
TMP_DIR=${HOME_DIR}/tmp
DER_DIR=${HOME_DIR}/Data/derivatives
SIMG=${HOME_DIR}/singImages/xcpengine-2019-09-03.img
FULL_COHORT=${HOME_DIR}/Data/sourcedata/cohorts/FuncCohort.csv
PIPELINE=${HOME_DIR}/Data/sourcedata/designs/fc-36p_scrub.dsn

## TMP cohort file with 1 line
HEADER=$(head -n 1 $FULL_COHORT)
LINE_N=$( expr $SGE_TASK_ID + 1 )
LINE=$(awk -v LINE_N=$(($SGE_TASK_ID + 1)) 'NR==LINE_N' $FULL_COHORT)
TMP_COHORT=${FULL_COHORT/FuncCohort/tmpFCohort-${SGE_TASK_ID}}
echo $HEADER > $TMP_COHORT
echo $LINE >> $TMP_COHORT

# random sleep so that jobs dont start at _exactly_ the same time
sleep $(( $SGE_TASK_ID % 10 ))

singularity run -B /mnt:/mnt \
    $SIMG \
    -c $TMP_COHORT \
    -d $PIPELINE \
    -o $OUT_DIR \
    -r $DER_DIR \
    -i $TMP_DIR
```
