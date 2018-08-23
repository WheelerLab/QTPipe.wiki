As an easy means of performing eQTL analysis, a wrapper script calling all the necessary softwares has been provided. This script performs the following analyses:

* Raw sequence quality analysis with FASTQC
* Sequence Alignment with STAR
* Transcript gene quantification with Salmon
* eQTL identification with MatrixEQTL

along with several intermediate scripts which perform file processing needed to transform data into the appropriate input for each software.

## Running eQTL analysis 
The script is simply called eqtl and running it can be as simple as typing `./eqtl`. However please be aware that the script has many defaults incorporated into it that the user should change to suit their needs. These defaults define the location of the many files and folders to be used and/or generate by this pipeline and can be changed with your preferred text editor. These defaults are located at the very top of the script and while not required to be changed, it is recommended that users do so to suit their machine. Users do not have to change these only if they plan to write out every flag to begin with

```
#List of Defaults as well as examples from the developers machine

AnnotationFileDefault=~/Data/GenCode/gencode.v28.annotation.gtf   #full path to your annotation file
BamDirectoryDefault=~/testruns/StarAlignments   #Can be left as is, will create this folder and place alignment files inside
FastqDirDefault=~/Data/gEUVADIS_RNASeq   #Folder containing your raw sequences
FastQCDirDefault=~/testruns/   #Can be left as is, will create this folder and place FastQC results inside
GenomeFileDefault=~/Data/GenCode/GRCh38.primary_assembly.genome.fa   #full path to your genome reference fasta file
MeanThresholdDefault=0.1 #Can be left as is, threshold you'd like to filter your quantification results by
QuantDirectoryDefault=~/testruns/SalQuant/ #Can be left as is, will create this folder and place quantification results inside
SampleListDefault=~/sample_list.txt #Can be left as is, the list of samples 
SampleNumberDefault=10 #number of samples you wish to process in the given run
SNPGenotypeFileDefault=~/testSNPgenotype.txt   #txt file containing all the SNP genotypes of all samples in your pool (all samples being processed must be contained in this file but not all samples contained in this file must be processed)
SNPLocationFileDefault=~/testSNPlocation.txt   #txt file containing all the SNP locations of all samples in your pool (all samples being processed must be contained in this file but not all samples contained in this file must be processed)
SNPOutDefault=~/Data/SNPdata   #Where you would like your processed snp files to be written
TranscriptFileDefault=~/Data/GenCode/gencode.v28.transcripts.fa   #Full path to fasta files containing your reference transcriptome
TagDefault=tag
VarThresholdDefault=0.1   #Can be left as is, threshold youd like to filter your quantification results by. 
VCFFileDefault=~/Data/SNPdata/chr1-22.vcf.gz   #VCF file for all 22 chromosomes

## Options
```
      -a or --annotationfile 
            path to annotation file

      -b or --bamdirectory 
            name for directory containing bamfiles. If doesn't exist and running STAR, will create directory
      -f or --fastqdirectory 
            directory containing the fastq files to be processed
      -fqc or --fastqcdirectory
            directory where you'd like to write Summary_FastQC files
      -g or --genomefile
            path to the genome file
      -id or --indexdirectory 
            directory containing STAR index. Will create index here if running indexing.
      -l or --libtype
            Library type used for salmon. By default salmon will sutomatically infer what type it is (paired end vs single etc.)
      -m or --meanthreshold
            Threshold used for salmon quantification parser script. Will remove genes that have a mean expression less than the threshold
      -n or --samplenumber
            Number of samples you would like to process
      -q or --quantdirectory
            directory where quantification results will be written. If doesn't exist will create directory.
      -ri or --runindex
            accepts T or F - would you like to run Indexing? By default F
      -s or --samplelist
            list of Fastq samples you'd like to process in the Fastqdir. Please see file requirements for formatting
      -sg or --SNPgenotype
            Path to file containing your SNP genotypes for all samples processed
      -sl or --SNPgenotype
            Path to file containing SNP Locations for all samples processed
      -so or --SNPout
            Directory where you would like to write your processed SNP file to. The SNP genotype and location files will be filtered to correspond to the samples you are processing.
      -t or --transciptfile
            Path to transcript file
      -tag
            Tag for snp processing, will label the processed snp file with the tag
      -v or --variancethreshold
            Threshold used for salmon quantification parser script. Will remove genes that have expression variance less than the threshold.
      -VCF
            Path to the VCF file for all chromosomes and samples in your pool
```
