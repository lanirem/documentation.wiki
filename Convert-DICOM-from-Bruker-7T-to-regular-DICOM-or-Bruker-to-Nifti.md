Paravision adds a slope to all DICOM T1w data (that we know). This produces errors in our structural scripts. To avoid this, we need to do several steps:

### Bruker DICOM to normal DICOM (no slope).

1. Download DCMTK

`sudo apt install dcmtk`

2. Prepare to run the command.

For this, we need to copy the `*.dcm` from the original folder to a new folder. I recommend this because the old data is rewritten and you NEVER want to overwrite your originals.

`mkdir dicom_new/subject1`
`cp dicom_raw/subject1/*.dcm dicom_new/subject1/`

3. Run `dcmodify` each subject or make a script.

`dcmodify -e 0028,1052 -e 0028,1053 -e 0028,1054 dicom_new/subject1/*`

This will delete the line with the slope and get your data with raw intensity for analysis.

### Script example

```#!/bin/bash


root=/media/egarza/Elements2/projects/INB/LANIREM/pilotoMn/data
dicom=/media/egarza/Elements2/projects/INB/LANIREM/pilotoMn/data/dicom_seq
mincdir=/media/egarza/Elements2/projects/INB/LANIREM/pilotoMn/data/minc

for file in ${dicom}/AH53_nomn

do 

i=$(basename $file)

# Remove rescale

dcmodify -e 0028,1052 -e 0028,1053 -e 0028,1054 ${file}/*

# Copy Bak files

mv ${file}/*.bak ${root}/dicom_bak/${i}/

# Convert Dicoms to Minc

dcm2mnc -usecoordinates -anon -dname ${i} -fname ${i}_t1 ${file} ${mincdir}

done
```

### Bruker to Nifti

1. Install [Bruker2Nifti](https://github.com/SebastianoF/bruker2nifti).
2. Use the GUI or Command Line.

