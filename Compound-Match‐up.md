#### Identifying likely metabolite matches
The major bottleneck in untargeted metabolomics analysis is the identification of which compounds were present in the samples run through mass spectrometry. A wide variety of algorithms or methods look to improve upon this, from MS/MS techniques to algorithms that aim to identify the "most likely" matches when searching say KEGG. However, another simple approach for untargeted approaches is a simple comparison of mz's to a known list of compounds. For example, in the June lab we work with potential adducts of Hydrogen, sodium, potassium, and each of the possible combinations. 

#### Functions within
1. Look-up all compounds identified by mummichog
2. Identify the compounds that were enriched (i.e., found in pathways identified by mummichog)
3. Manual look-up either one by one or with an exact mass list


#### Input for 1
| Query.Mass | Match.Compound | Matched.Form        | Mass.Diff  |
| ---        | ---            |   ---               | ---        |
| 550.27536  | C01921         | M+HCOOK[1+]         | 0.002246   |
| 549.24865  | C00486         | M-H4O2+H[1+]        | 0.000899   |
| 552.90619  | C01284         | M-CO+H[1+]          | 0.001127   |
| 259.11356  | C00670         | M(C13)+H[1+]        | 5.55E-05   |
| 260.116601 | C15522         | M(S34)+H[1+]        | 0.001127   |
| 260.116608 | C15522         | M(Cl37)+H[1+]       | 0.000273   |


#### Input for 2
| Pathway | Pathway total | Hits.total | Hits.sig | Expected | FET | EASE | Gamma | Emp.Hits | Empirical | Pathway Number | Cpd.Hits |
| ------------- | ---------- | -------- | -------- | --- | ---- | ----- | -------- | --------- | -------------- | -------- | -------- | 
| Glycolysis / Gluconeogenesis | 23 | 2 | 1 | 0.28705 | 0.20784 | 1 | 1 | 9 | 0.09 | P1 | C00036 |
| Citrate cycle (TCA cycle) | 16 | 2 | 1 | 0.19969 | 0.20784 | 1 | 1 | 9 | 0.09 | P2 | C00036 | 
| Fructose and mannose metabolism | 18 | 3 | 1 | 0.22465 | 0.29586 | 1 | 1 | 15 | 0.15 | P3 | C02985 |


#### Input for 3
| Query.Mass | 
| ---        |   
| 550.27536  |
| 549.24865  | 
| 552.90619  |
| 259.11356  |
| 260.116601 |
| 260.116608 |

























