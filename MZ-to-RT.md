### Rematching mass-to-charge ratios and retention times
A common pitfall of untargeted metabolomics studies that utilize MetaboAnalyst is the lost retention time and mass-to-charge ratio match-up in the files. This functionality aims to mitigate this mismatch to ensure that the mass-to-charge ratio and the retention time can be considered in post-processing analysis. 

#### Input XCMS file
| mzmed   | mzmin  | mzmax  | rtmed | rtmin | rtmax | npeaks | $Study Name | mean  | maxint  | S1    | S2   | S3    | ... | isotopes | adduct | pcgroup |
| -----   | -----  | -----  | ----- | ----- | ----- | ------ | ----------- | ----  | ------  | ---   | ---  | ---   | --- | -------- | ------ | ------- |
| 72.987  | 72.986 | 72.988 | 14.76 | 14.52 | 14.94 | 42     | 41          | 96905 | 10542.1 | 21296 | 9017 | 15183 | ... |          |                | 53      |
| 84.959  | 84.949 | 84.962 | 6.42  | 6.09  | 7.03  | 77     | 69          | 10347646 | 1668226 | 1665385 | 1452868 | 1715820 | ... | | | 3| 
| ...  | ... | ... | ...  | ...  | ...  | ...     | ...          | ... | ... | ... | ... | ... | ... | | | ...| 

### Input peaks-to-pathways
