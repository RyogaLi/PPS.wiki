From the raw alignment out put from `mpileup`, the following criteria are applied to filter out unwanted variants.

* The gene should be covered fully. Gene length should match (or greater than) the gene length specified in reference file
```
* After sorting the average read depth for each gene, we take only top 3 genes and their variants. 
```

 