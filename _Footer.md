## List Samples

## sample list format

The sample list follows a fairly simple format. 
1. There should be no headers
2. The first column should be a list of samples
3. One sample name per line
4. Sample names should not contain any file types (for example .fastq and/or .gz endings can be removed from the name e.g. sample1.fastq becomes sample1)
5. Sample names should not contain any path information (for example /home/data/sample1.fastq can be listed as sample1)
6. Sample names should not contain any of its end information (For example with paired end files you may have sample1_R1.fastq and sample1_R2.fastq. These may be reduced to simply sample1.)
7. The sample list should not contain any duplicates (For example with paired end files you may have sample1_R1.fastq and sample1_R2.fastq. These may be reduced to simply sample1)

## Automatic name translation
Often times the sample names that fastq files are tagged with differ from how they need to be presented downstream. For example, genotype files may contain unique identifiers that differ from the fastq file names. With this in mind it is possible to introduce different names for your samples early on in the pipeline. To do this users can optionally introduce a second column of sample names to the sample list. The first column will still identify the correct input sample and outputs will simply be renamed to match the corresponding name in the second column. This name translation step will only take place during alignment steps. As such if users need to translate names they should do this right from the beginning Users only need to make this list once and it will not interfere with analysis downstream.

## Generating the sample list
an easy and quick way to generate the sample list is using the unix command `ls | cut -f 1 -d <delimeter> > sample_list.txt`. This will cut file names into chunks that can be easily selected by the user. Please see the cut manual page for more details 