As with any analysis the first true step is to perform quality control. FastQC is a well documented tool that is used to a evaluate a variety of statistics relevant to sequence quality. Filtering and trimming based on these statistics is currently up to user discretion and is assumed to have been completed before starting this pipeline. 

## Concordance with genotype files
It is strongly recommended that sample names within the genotype files are the same as the sample tag of your starting files. If names differ then names should be changed or a translation column should be introduced as mentioned in the List Samples format. It is up to users to determine the name translation.

Additionally It is strongly recommended that users remove any sample that is not genotyped now instead of later, if performing any kind of QTL analysis. To this end users can use the `sample_filtering.R` script. Given a genotype file in matrix eqtl format and a sample list, the script removes any samples from the list that are not contained in the header of the genotype file.

```
Rscript sample_filtering.R --samplelist path/to/sample_list.txt --snpgenotype path/to/SNPGenotype.txt.gz --outputdir /home/user/
```
When running this sample filtering please be aware about the effect of having two columns. If a second column exists for translation it is assumed that these names match the genotype file. Sample filtering will search this second column of names for matching IDs in the genotype file.

## How to run FastQC
Unlike the rest of this script FastQC does not require a wrapper script as it can be run easily on a large number of samples. FastQC treats every file fed to it as an indpendent sample, whether paired end or not, allowing for independent validation of sequence quality for reads. To run FastQC on a large quantity of files one can simply feed it a list of files to run on or use wildcards as follows:

```
fastqc r1.fastq.gz r2.fastq.gz r3.fastq.gz #etc
#or with wildcards
fastqc *.fastq.gz
```
from there you only need to unzip the folders and extract what you're looking for
```
unzip *fastqc.zip
#see unzip manual page for more options
```
What statistics to filter by are up to user discretion. Once it is decided what samples to remove, these should be removed from your sample list to reflect this