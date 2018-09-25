Prior to complete analysis with MatrixEQTL and sQTLseekeR users must create snp files containing the sample genotype as well as the snp location. The samples in these files must be in the same sample order as within the outputs of salmon_loop. Additionally, it is necessary to remove any snps that do not demonstrate genotype change among samples. All told SNP prefiltering is meant to accomplish the following:

1. Subset the snp file to only contain your sample population.
2. Ensure that the order of all samples matches between expression files and genotype files
3. Remove and snps that do not show a change in genotype across the subset

You'll notice that this does not remove any individuals who have not been genotyped from quantification files. For this reason it is necessary that samples that are ungenotyped to have already been removed and that this is reflected in the total_population quantification files.

## Pre filtering for MatrixEQTL format