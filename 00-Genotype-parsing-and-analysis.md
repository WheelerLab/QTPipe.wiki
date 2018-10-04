For greatest ease of use it is best that users parse their genotype files into matrix eqtl format first. Many features of this pipeline have been implemented with this in mind, so while it is not completely necessary to do so it will be significantly easier to filter and parse files downstream.

## Matrix eQTL format
Since the main analysis of this pipeline is to run matrix eqtl genotypes files should be parsed in matrix eqtl format. MEQTL format consists of an N rows and M columns where each row is a different snp and each column is a different sample, along with an additional row/column of sample names/SNP IDs ([example](http://www.bios.unc.edu/research/genomic_software/Matrix_eQTL/Sample_Data/SNP.txt)). Each data point is then the sample genotype for that particular snp. '0' represents no alternative snp present at that locus, 1 represents one alternative snp present, and 2 represents two alternative snps present at that locus. Along side this, there needs to be a SNP location file which defines in three columns the SNP ID, the chromosome, and the snp position (bp)

## Parsing from VCF format

The pipeline pipeline has a script to parse directly from vcf format. Using the script `vcf_to_matrix.py` users can directly generate the `SNPGenotypes.txt.gz` and the `SNPLoc.txt.gz` files. By default it makes these files in the current directory.

```
python3 vcf_to_matrix.py --VCF genotypes.vcf --outputdir /home/user/
```