## Comparing different type of reference files
1. Using the old reference file: Total genes: **21981**
2. Using new reference file with duplicated sequences removed (if duplicate, select HIP sequences): Total sequences: **7797**
3. Alignment rate compare **BLUE: Old; GREEN: New**:
![](https://raw.githubusercontent.com/RyogaLi/PPS/master/plots/alignment_rate.png)

```
?? align the sequences twice to all genes and subset(targeted) genes and get overlapped genes
```

## Gene counts in each well after variant calling
1. With old reference file
![](https://raw.githubusercontent.com/RyogaLi/PPS/master/plots/gene_count_old_ref.png)
2. With new reference file
![](https://raw.githubusercontent.com/RyogaLi/PPS/master/plots/gene_count.png)

```
* From the fully aligned genes, take top 3 with highest read depth
* create plots for read depth - done, but not intuitive
* create spreadsheet: file name;gene_1;gene_1_rd;gene_2;gene_2_rd;gene_3;gene_3_rd
```

## Variant calling
1. SNP and INDEL counts
```
? how to represent the data?
```