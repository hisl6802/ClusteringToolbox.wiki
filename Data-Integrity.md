### Data Integrity Check

Should you do any analysis in R especially with a row of data containing multiple of the same value you will end up with double decimals that are not interpreted in this code. Data integrity aims to address this challenge by removing double decimals from the first column of the submitted data sheet. Thus, if you get data from R and have a column or row with double decimals, place that column/row in the first column and data integrity will remove extra decimal.  

| Original | Fixed |
| -------- | ----- |
| 124.23.1 | 124.23 |
| 874.12.2 | 874.12 |
| 537.78.1 | 537.78 |
| 219.45.4 | 219.45 |


Any other data contained in the submitted excel workbook will be returned as is.