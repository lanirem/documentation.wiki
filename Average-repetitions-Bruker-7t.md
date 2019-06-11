If the animal is ex-vivo (did not move), then you can directly average.
Otherwise, I prefer to include registration using `antsRegistration`

This is an example from a T1w FLASH for DBM.

Transform the nifti (Bruker2Nifti) to MNC. Then use ants.

```
antsRegistration --dimensionality 3 --float 0 --output [reg,rat2_reg.mnc] --interpolation Linear --use-histogram-matching 0 --initial-moving-transform [rat1.mnc,rat22.mnc,1] --transform Rigid[0.1] --metric MI[rat1.mnc,rat22.mnc,1,32,Regular,0.25] --convergence [1000x500x250x100,1e-6,10] --shrink-factors 1x1x1x1 -s 0x0x0x0vox -v
```

Then you average

```
mincaverage rat1.mnc rat2.mnc rat_out.mnc
```
