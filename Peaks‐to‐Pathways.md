#### Peaks-to-pathways file generation
This functionality aims to further streamline metabolomics analysis by allowing users to submit clusters and/or dysregulated metabolites and get out files that can be submitted to mummichog for pathway enrichment analysis. This currently expects that the user wants to submit files to mummichog with retention time. 

#### Note: Analysis in the June Lab has suggested that the use of retention severely impacts pathway identification. 

#### Input file 1: Original Data
| mz   | S1        | S2        | S3        | S4        | S5        | S6        | S7        | rtmed |
| ---  | ---       | ---       | ---       | ---       | ---       | ---       | ---       | ---   |
|      | G1        | G1        | G1        | G1        | G2        | G2        | G2        |       |
|60.04 | $I_{11}$  | $I_{12}$  |  $I_{13}$ |$I_{14}$   |$I_{15}$   |  $I_{16}$ |  $I_{17}$ | 3.21  |
|61.04 | $I_{21}$  | $I_{22}$  |  $I_{23}$ |$I_{24}$   |$I_{25}$   |  $I_{26}$ |  $I_{27}$ | 3.62  |
|.     |           |           |           |.          |           |           |           |.      |
|.     |           |           |           |.          |           |           |           |.      |
|.     |           |           |           |.          |           |           |           |.      |
|62.04 | $I_{31}$  | $I_{32}$  |  $I_{33}$ |$I_{34}$   |$I_{35}$   |  $I_{36}$ |  $I_{37}$ | 3.62  |
|69.99 | $I_{41}$  | $I_{42}$  |  $I_{43}$ |$I_{44}$   |$I_{45}$   |  $I_{46}$ |  $I_{47}$ | 9.33  |

#### Input file 2: Directory of cluster files


#### Output File
All metabolites in cluster files will be given a p-value of 0.04. 

| m.z   | p.value | r.t   | 
| ----- | ------- | ---   |
| 60.04 | 0.04    | 3.21  |
| 61.04 | 0.04    | 3.62  |
| .     |
| .     |
| .     |
| 62.04 | 1       | 3.62 |
| 69.99 | 1       | 9.33 |


#### A .csv file will be generated for each cluster file in the directory