Often times genotype files (like the ones generated earlier by vcf_to_matrix.py) contain more individuals than exist in our sample population or may be ordered differently. Prior to running matrixEQTL it is good practice to perform a formatting check. Between our snp and expression files we must:

1. Subset the snp file to only contain the sample population.
2. Ensure that the order of all samples matches between expression files and genotype files
3. Remove any snps that do not show a change in genotype across the subset

You'll notice that this does not remove any individuals who have not been genotyped from quantification files. It is assumed and necessary that samples that are ungenotyped have already been removed and that this is reflected in the total_population quantification files.

Expression files for MatrixEQTL should already be properly formatted. In order to check that genotype files match these expression files run the `SNP_subset.R` script like so:

```
Rscript SNP_subset.R --samplelist Path/to/sample_list.txt --snpgenotype Path/to/SNPGenotypes.txt.gz --snplocation Path/to/SNPLoc.txt.gz --outputdir out --tag example_label
```