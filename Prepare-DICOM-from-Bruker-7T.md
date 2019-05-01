Paravision adds a slope to all DICOM T1w data (that we know). This produces errors in our structural scripts. To avoid this, we need to do several steps:

1. Download DCMTK

`sudo apt install dcmtk`

2. Prepare to run the command.

For this, we need to copy the `*.dcm` from the original folder to a new folder. I recommend this because the old data is rewritten and you NEVER want to overwrite your originals.

`mkdir dicom_new/subject1`
`cp dicom_raw/subject1/*.dcm dicom_new/subject1/`

3. Run `dcmodify` each subject or make a script.

`dcmodify -e 0028,1052 -e 0028,1053 -e 0028,1054 dicom_new/subject1/*`

This will delete the line with the slope and get your data with raw intensity for analysis.

